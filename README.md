# Fixing GNOME Remote Desktop: double login, wrong password, and port 3390 disconnects

GNOME Remote Desktop can run in two different modes:

- **Remote Login** is a system-level service. It normally listens on port `3389` and presents the GDM login screen.
- **Desktop Sharing** is a user-level service. It shares an existing GNOME desktop session. When port `3389` is occupied, it commonly moves to port `3390`.

Running both modes at once can make the problem look like a bad Ubuntu password, a broken login screen, or an RDP client failure. In the case documented here, the final blocker was much simpler:

```text
[RDP] Credentials are not set, denying client
```

The user-level Desktop Sharing daemon was listening, but it had no stored RDP credentials.

> [!IMPORTANT]
> Keep an SSH session open while changing remote-desktop services. Disabling the service that owns your current RDP connection will disconnect you immediately.

## Tested environment

This guide was developed and validated with:

- Ubuntu 26.04 LTS
- GNOME Shell 50.1
- `gnome-remote-desktop` 50.0-0ubuntu2
- Wayland

Other Ubuntu and GNOME releases may use different commands, ports, or settings labels.

## Symptoms

- The RDP password does not appear to match the Ubuntu account password.
- After RDP authentication, GNOME displays a second Ubuntu/GDM login screen.
- Port `3389` works, but always goes through GDM.
- Port `3390` accepts the connection and then closes, reports an internal error, or hangs at **Configuring remote session**.
- GNOME Settings shows Remote Login enabled, but the **Unlock** button is ineffective.
- Clipboard redirection stops working after the RDP connection is repaired.

## Root-cause map

| Observed behavior | Root cause | Resolution |
|---|---|---|
| Second GNOME login | The client is using system Remote Login on `3389`. | Use user Desktop Sharing and disable Remote Login after testing. |
| RDP password differs from the Ubuntu password | GNOME stores separate RDP credentials. | Set the Desktop Sharing credentials explicitly. |
| Port `3390` hangs or closes | The user daemon is listening without stored credentials. | Reset the credentials and restart the user service. |
| Clipboard is unavailable | Clipboard redirection is disabled in the Windows RDP profile. | Set `redirectclipboard:i:1` and reconnect. |
| `Unknown monitor` appears in logs | The GNOME session may be stale, headless, or missing an active display. | Verify the active Wayland session and Mutter display state. |

## Final working arrangement

| Component | State |
|---|---|
| GNOME session | Existing local Wayland session is active on `seat0` |
| Desktop Sharing | Enabled for the logged-in desktop user |
| User service | `gnome-remote-desktop.service` is active under `systemctl --user` |
| View-only mode | Disabled |
| RDP credentials | Explicitly configured for Desktop Sharing |
| Connection | `ubuntu-host:3390` in the example below |
| System Remote Login | Disabled after Desktop Sharing is confirmed working |
| Clipboard | Enabled in the Windows RDP profile |

Port selection is negotiated. If service configuration changes or the daemon restarts, verify the actual listener instead of assuming it will remain on `3390`.

## Repair procedure

### 1. Keep a recovery connection open

Connect over SSH and leave that terminal open until Desktop Sharing has been tested successfully.

### 2. Find the local graphical session

```bash
loginctl list-sessions
```

Identify the session belonging to the desktop user and associated with `seat0`, then inspect it:

```bash
loginctl show-session SESSION_ID \
  -p Name -p Type -p Class -p Active -p Remote -p State -p Display
```

Expected values include:

```text
Name=YOUR_USER
Type=wayland
Class=user
Active=yes
Remote=no
State=active
```

### 3. Confirm that GNOME sees a display

```bash
gdbus call --session \
  --dest org.gnome.Mutter.DisplayConfig \
  --object-path /org/gnome/Mutter/DisplayConfig \
  --method org.gnome.Mutter.DisplayConfig.GetCurrentState
```

The output should contain an active connector and a current display mode. If it does not, Desktop Sharing has no display to capture. Check the physical monitor, a display dummy adapter, and the active GNOME session.

### 4. Reset the Desktop Sharing credentials

Run this as the logged-in desktop user:

```bash
grdctl rdp set-credentials
```

Enter the Desktop Sharing username and password when prompted.

These are RDP credentials stored by GNOME. They are separate from the Linux account password, although you may deliberately choose the same password.

The interactive form avoids placing a password in shell history. Current GNOME documentation supports entering credentials through standard input. Some `grdctl` man pages also document the noninteractive form:

```bash
grdctl rdp set-credentials USERNAME PASSWORD
```

Avoid the noninteractive form on shared systems because the password can be exposed through shell history or process inspection.

### 5. Restart the user service

```bash
systemctl --user enable --now gnome-remote-desktop.service
systemctl --user restart gnome-remote-desktop.service
```

### 6. Verify the service and ports

```bash
grdctl status
systemctl --user status gnome-remote-desktop.service --no-pager -l
sudo ss -lntp | grep -E ':(3389|3390)\b'
```

Test Desktop Sharing from Windows using:

```text
ubuntu-host:3390
```

Use the Desktop Sharing username and password configured in the previous step.

### 7. Disable Remote Login only after Desktop Sharing works

Run these commands through SSH or a proven Desktop Sharing connection:

```bash
sudo grdctl --system rdp disable
sudo systemctl disable --now gnome-remote-desktop.service
```

Disabling the system service will immediately terminate an active port `3389` Remote Login session.

## Windows `.rdp` profile

```text
full address:s:ubuntu-host:3390
username:s:YOUR_USER
prompt for credentials:i:1
screen mode id:i:2
session bpp:i:32
redirectclipboard:i:1
audiomode:i:2
authentication level:i:2
enablecredsspsupport:i:1
```

`authentication level:i:2` tells the Microsoft client to show a warning and let the user choose whether to continue when server authentication cannot be verified.

On the first connection, Windows may display a certificate or unknown-publisher warning. Verify that the hostname and certificate fingerprint match the intended Ubuntu host before continuing.

Clipboard redirection is negotiated when the session starts. Fully disconnect and reconnect after changing:

```text
redirectclipboard:i:1
```

The same setting is available in **Remote Desktop Connection → Show Options → Local Resources → Clipboard**.

If stale Windows credentials are suspected:

```powershell
cmdkey /list
cmdkey /delete:TERMSRV/ubuntu-host
```

## Validation checklist

- [ ] The local desktop session is active, Wayland, and associated with `seat0`.
- [ ] Mutter reports an active display connector and display mode.
- [ ] `grdctl status` reports RDP enabled and `View-only: no`.
- [ ] The user-level `gnome-remote-desktop` service is active.
- [ ] A listener exists on the Desktop Sharing port.
- [ ] The Windows client establishes a TCP connection.
- [ ] The journal no longer reports `Credentials are not set`.
- [ ] RDP opens the existing desktop without a GDM login screen.
- [ ] System Remote Login is disabled after testing.
- [ ] Clipboard copy and paste works in both directions.

## Diagnostic commands

### Services and ports

```bash
sudo grdctl --system status
grdctl status
sudo systemctl status gnome-remote-desktop.service --no-pager -l
systemctl --user status gnome-remote-desktop.service --no-pager -l
sudo ss -lntp | grep -E ':(3389|3390)\b'
```

### Confirm an active connection

Leave the Windows RDP window open and run:

```bash
sudo ss -tnp | grep ':3390'
```

An established connection should appear as `ESTAB`.

### Read logs from the exact user daemon

```bash
pid=$(systemctl --user show -p MainPID --value gnome-remote-desktop.service)
sudo journalctl -b _PID="$pid" --no-pager -l | tail -n 100
```

Filtering by the daemon's actual PID can reveal errors that are missed by a short time-window query.

## Messages that may not be the final blocker

| Message | Meaning |
|---|---|
| `Init TPM credentials failed ... using GKeyFile as fallback` | A fallback credential store is being used; this is not automatically fatal. |
| `Cannot load libcuda.so.1` or `libnvidia-encode.so.1` | NVIDIA hardware encoding is unavailable; software encoding may still work. |
| `Did not initialize VAAPI` | Video acceleration failed; this is not necessarily an RDP authentication failure. |
| `MIC verification failed` or CredSSP errors | Authentication negotiation failed during that attempt, but check the later successful path and the stored credentials. |
| `Unknown monitor` | Check for a stale, headless, or display-less GNOME session. |

## Recovery

If Desktop Sharing is broken and SSH still works, temporarily restore Remote Login:

```bash
sudo systemctl enable --now gnome-remote-desktop.service
sudo grdctl --system rdp enable
sudo ss -lntp | grep ':3389'
```

Port `3389` will again present the GDM login workflow. Disable it after Desktop Sharing is repaired and tested.

To repair Desktop Sharing credentials:

```bash
grdctl rdp set-credentials
systemctl --user restart gnome-remote-desktop.service
```

## Automatic login after reboot

Desktop Sharing exposes an existing desktop. If this machine is intended to provide a persistent remote desktop after reboot, automatic login may be required:

```bash
sudo grep -nE 'AutomaticLogin|WaylandEnable' /etc/gdm3/custom.conf
```

The relevant entries are:

```ini
[daemon]
AutomaticLoginEnable=true
AutomaticLogin=YOUR_USER
```

> [!WARNING]
> Automatic login reduces local physical security. Use it only when that tradeoff is acceptable.

## Avoid these recovery mistakes

- Do not create a new Ubuntu account before identifying whether the problem is mode selection or missing RDP credentials.
- Do not disable the system RDP service from inside the only active `3389` connection without an SSH fallback.
- Do not terminate `loginctl` sessions blindly.
- Do not recursively change ownership of an entire home directory without evidence of an ownership problem.
- Do not assume the service is on `3389` or `3390`; inspect the active listeners.
- Do not put an RDP password directly in a command unless you understand the shell-history and process-list exposure.

## Quick repair

If Desktop Sharing accepts a connection but hangs during setup:

```bash
grdctl rdp set-credentials
systemctl --user restart gnome-remote-desktop.service
grdctl status
sudo ss -lntp | grep -E ':(3389|3390)\b'
```

Then reconnect to the port reported by the service.

## References

- [GNOME Remote Desktop project documentation](https://github.com/GNOME/gnome-remote-desktop)
- [GNOME help: Remote Login](https://help.gnome.org/users/gnome-help/stable/remote-login.html)
- [Ubuntu `grdctl` manual page](https://manpages.ubuntu.com/manpages/resolute/man1/grdctl.1.html)
- [Microsoft: Supported RDP properties](https://learn.microsoft.com/azure/virtual-desktop/rdp-properties)

# View the Omarchy desktop with screen-relay

Stream the existing Hyprland desktop to a Mac browser over an SSH tunnel. This is desktop access, not a replacement for SSH or local boot recovery.

The user reported partial success with screen-relay 0.2.0 on 15 December 2026 after creating a headless output and attaching to it. This is a manual trial, not a verified unattended service. Upstream lists Hyprland, including Omarchy, as untested. Reboot recovery, locking, clipboard, audio, input fidelity, and performance have not been established.

## Before starting

- Keep SSH available independently of the desktop stream.
- Run host commands as the user who owns the running Omarchy desktop, not a separate coding account. Remote control has that user's authority.
- Use Node 22 or newer. Install the CLI in that user's environment; an npm global installation under another account may not be available.
- Keep the engine on loopback. Do not add `--bind 0.0.0.0`, public routing, or firewall exceptions for this recipe.

All values below are examples. Replace `desktop-user@host.example` with the desktop account and its private SSH destination. Display names and Hyprland instance indexes must come from discovery, not from these examples.

## 1. Install the Wayland backend on the HP

```sh
npm install -g screen-relay
screen-relay install --backend wayland
```

The second command installs system dependencies and builds the engine; it can take several minutes and may need sudo. The npm install alone does not install the engine.

**Omarchy update guard:** the Arch installer invokes `pacman -Syu`. If Omarchy blocks a direct system upgrade, stop and follow [Update the host](update-and-recover.md#update-the-host), using `omarchy update`. Do not set `OMARCHY_ALLOW_DIRECT_PACMAN` to bypass the guard. Retry the backend installation afterward. If it still requests a blocked upgrade, review its printed dependency list, install those dependencies with `sudo pacman -S --needed` after the supported update, then retry the build. Do not use `pacman -Sy` or blindly copy the X11 dependency list for Wayland.

The installer retained the existing X11 backend when adding Wayland during the trial. PipeWire was detected, so PulseAudio installation was skipped. Do not replace PipeWire just to clear the doctor's PulseAudio warnings.

## 2. Find the existing Omarchy session

If a disposable screen-relay desktop is running, close any work in it before stopping it:

```sh
screen-relay down
```

Skip `down` if there is no session. It stops relay-managed apps and desktops; it does not stop an attached external Hyprland session.

In the desktop user's HP shell, including over SSH:

```sh
pgrep -a -u "$(id -u)" -x Hyprland
hyprctl instances
find "/run/user/$(id -u)" -maxdepth 1 -type s -name 'wayland-*'
```

Match the Hyprland instance's `wl socket` to the socket found under that user's runtime directory. Stop if there is no running Hyprland session: this guide attaches to a logged-in desktop and does not configure autologin.

In the following examples, `0` selects the first instance, and `wayland-1` is its discovered socket. If multiple instances exist, select the intended one rather than assuming index `0`.

```sh
hyprctl -i 0 monitors all
```

An empty monitor list means there is no output to capture, even though Hyprland is running. Only then create a temporary virtual monitor in the existing session:

```sh
hyprctl -i 0 output create headless
hyprctl -i 0 monitors all
```

Record the resulting monitor name. The example below uses `HEADLESS-1`; use an existing active monitor instead when one is available. Do not create another output on every reconnect.

## 3. Attach screen-relay to that output

On the HP, using the discovered socket and monitor names:

```sh
export XDG_RUNTIME_DIR="/run/user/$(id -u)"
screen-relay up -d --backend wayland --display wayland-1 --output HEADLESS-1
```

Expect a ready session and a loopback viewer URL. If an earlier session is still running, stop only that screen-relay session before retrying.

| Command | What it streams |
|---|---|
| `screen-relay up -d` | Normally a separate X11/XFCE desktop, not Omarchy |
| `screen-relay up -d --backend wayland` | A separate headless sway desktop, not Omarchy |
| `screen-relay up -d --backend wayland --display wayland-1 --output HEADLESS-1` | The selected output of the existing Omarchy session |

An SSH shell normally has no `WAYLAND_DISPLAY`. Passing `--display "$WAYLAND_DISPLAY"` when it is empty fails; removing `--display` creates a different desktop instead of fixing attachment.

## 4. Open it from the Mac

In a separate **Mac terminal**, run the tunnel and leave it open:

```sh
ssh -N -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 \
  -L 18080:127.0.0.1:8080 desktop-user@host.example
```

Open **http://127.0.0.1:18080** in current Chrome. The example uses local port `18080` to avoid a local `8080` conflict with an editor or agent client's forwarding. The HP engine still listens on port `8080`. The Mac needs neither the CLI nor the engine.

Use the manual tunnel if an agent client's clickable port link does not work. If the SSH connection closes, reconnect the tunnel and refresh the page; do not create another desktop or virtual output.

Check the image, typing, pointer, workspace switching, and reconnect behavior before relying on remote control. Successful engine startup alone does not prove these work. Browser and macOS shortcuts may intercept desktop shortcuts.

## Diagnose failures

On the HP, as the desktop owner:

```sh
screen-relay status
screen-relay logs engine
SCREEN_RELAY_BACKEND=wayland screen-relay doctor
```

| Symptom | Next step |
|---|---|
| `screen-relay: command not found` | Check the current user and Node/npm environment; install the CLI for the desktop owner. |
| `--display is empty` | Discover the existing socket and pass its name explicitly. |
| XFCE or a sway terminal appears instead of Omarchy | Stop the disposable session and attach using `--display` and `--output`. |
| `No Wayland outputs available; available outputs: (none)` | Check the selected Hyprland instance and `monitors all`; create a headless output only if none exists. |
| Engine exits after attachment | Read its log before reinstalling; Hyprland protocol compatibility is not guaranteed upstream. |
| Browser cannot connect | Check relay status and the Mac tunnel separately; server localhost is not Mac localhost without forwarding. |
| Audio warnings while using PipeWire | Do not install a conflicting audio server; investigate audio separately from video capture. |

## Stop and recover

On the HP, `screen-relay down` stops the stream. Close the Mac tunnel with Ctrl+C. The existing Omarchy session stays running.

To remove only the temporary output created for this trial, first move or save any windows using it, stop screen-relay, then run on the HP with your actual instance and output name:

```sh
hyprctl -i 0 output remove HEADLESS-1
```

This recipe does not persist the virtual output or start relay after reboot. After a compositor restart or host reboot, rediscover the session and outputs before attaching again. Keep local recovery access; neither screen-relay nor SSH can show firmware or repair a host whose network is down.

## Sources

- [screen-relay project and installation](https://github.com/vercel-labs/screen-relay)
- [Version-matched Wayland reference shipped with 0.2.0](https://github.com/vercel-labs/screen-relay/blob/v0.2.0/skills/core/references/wayland.md); the installed CLI also provides `screen-relay skills get core --full`.
- [Other Omarchy remote-desktop options](../research/omarchy-remote-desktop.md)

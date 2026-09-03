# <img width="40" height="40" alt="logo" src="https://github.com/user-attachments/assets/e7185b96-6336-4a6c-8f48-a14a2e68580c" />Features

## Desktop shell
Bottom launcher bar: Settings, Browser, Task Manager, Games, Terminal,
Install MiniOS. Top taskbar: running windows + clock. Built on bare
Openbox — no start menu, no extra desktop clutter.

## Settings
Seven tabs: Network, Display, Sound, Accounts, Power, Updates, Security.
Accounts uses real OAuth (Google/Microsoft "Sign in with" — needs your own
client ID registered with each provider).

## Browser
Firefox (genuine, from Debian's official repos) with an isolated profile,
plus a WireGuard VPN toggle. No bundled VPN network — bring your own
`.conf` from any provider you trust.

## Game Library
Scans locally installed Steam/Lutris libraries and shows launchable icons
— similar to Playnite. No login automation; you still sign into
Steam/Lutris/Epic normally, once, in their own windows.

## Task Manager
Live process list with CPU/RAM per process, End Task button.

## Admin Terminal
Root shell via `pkexec` — password-prompting, not passwordless.

## Install MiniOS
Calamares graphical installer, launchable from inside the live desktop —
so installing to disk is opt-in, not the only path in (unlike the classic
Debian installer flow this project moved away from).
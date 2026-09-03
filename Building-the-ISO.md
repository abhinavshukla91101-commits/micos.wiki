# <img width="40" height="40" alt="logo" src="https://github.com/user-attachments/assets/e7185b96-6336-4a6c-8f48-a14a2e68580c" /> Building the ISO

## Recommended: GitHub Actions (no local disk needed)

The `.github/workflows/build-iso.yml` workflow builds the entire ISO on
GitHub's servers, inside an actual `debian:bookworm` container (important —
see [[Troubleshooting]] for why that matters).

1. Go to the **Actions** tab → **Build MiniOS ISO** → **Run workflow**.
   (It also runs automatically on every push to `main`.)
2. Wait for it to finish green (30–60+ minutes).
3. Open the finished run → **Artifacts** → download `MiniOS-iso`.
4. Unzip that download — inside is `live-image-amd64.hybrid.iso`, the real
   bootable file.

**Important:** always trigger a *new* run via "Run workflow." Clicking
"Re-run jobs" on an old run replays the workflow file **as it existed at
that commit** — if you've since fixed something in the workflow, a re-run
won't include the fix.

## Alternative: build it yourself

Needs a real Debian/Ubuntu machine or VM (not GitHub Codespaces — see
[[Troubleshooting]] for why), root access, ~20GB free disk, and a real
internet connection.

```bash
sudo apt install live-build
cd live-build
sudo ./build.sh
```

## Testing the apps without building the ISO

Each app is a standalone GTK3 + Python script you can run on any Linux
box with the right packages installed:

```bash
sudo apt install python3-gi gir1.2-gtk-3.0 python3-psutil wireguard-tools network-manager
python3 apps/settings/settings_app.py
python3 apps/taskmanager/taskmanager_app.py
python3 apps/browser/vpn_toggle.py
```
# <img width="40" height="40" alt="logo" src="https://github.com/user-attachments/assets/e7185b96-6336-4a6c-8f48-a14a2e68580c" />Troubleshooting

Every one of these is a real error we hit building MiniOS, and the actual
fix that resolved it — not speculation.

## "boots into the Debian installer instead of the desktop"

Caused by `--debian-installer live` in `lb config`, which builds an
installer-centric ISO instead of a live-boot one. **Fix:** removed that
flag, added `live-boot`/`live-config`/`live-config-systemd`/`live-tools`
to the package list — these are the actual packages that make a
squashfs-based live boot work at all.

## "boots to a text terminal instead of the graphical desktop" (0wa1)

`lightdm.service` being enabled isn't enough by itself — the system's
default boot target also has to be `graphical.target`, or systemd boots
straight to a text console. **Fix:** added
`systemctl set-default graphical.target` to the build hook.

## `E: Package 'ubuntu-keyring' has no installation candidate`

Ubuntu ships an ancient `live-build` package (`3.0~a57`, ~2013-era) that
doesn't recognize the `bookworm` codename at all, and falls back to
assuming the target should match the *build host* — trying to install
Ubuntu's keyring into a Debian chroot. **Fix:** run the whole build inside
an actual `debian:bookworm` container in the GitHub Actions workflow
(`container: image: debian:bookworm`), so the real, current Debian
`live-build` is used instead.

## `Failed getting release file .../dists/bookworm/Release` (404)

Happens when `live-build` inherits the build host's own apt mirror (e.g.
Ubuntu's `archive.ubuntu.com`, which has no `bookworm` suite) instead of
Debian's. **Fix:** pin explicit mirrors in `lb config`
(`--mirror-bootstrap`, `--mirror-chroot`, etc. all pointing at
`deb.debian.org` / `security.debian.org`). Mostly moot now that the build
runs inside a real Debian container, but kept for the local-build path.

## "Cannot check Release signature" / missing keyring

Needed `debian-archive-keyring` installed on the *build host* even before
`live-build` starts, to verify Debian's signatures during debootstrap on
non-Debian hosts. `build.sh` installs it explicitly as its first step.

## `mounted with noexec or nodev` (inside GitHub Codespaces)

Codespaces mounts `/workspaces` with restrictions that block `debootstrap`
from creating device nodes / executing files inside the chroot. **Fix:**
build outside that mount (e.g. `~/minios-build`) — or better, just use the
GitHub Actions path, which doesn't have this restriction at all.

## Git push rejected: "non-fast-forward" / divergent branches

Standard git — your local branch and the remote had both moved. Fix is
always: `git pull --no-rebase origin main` (resolve any real conflicts),
then `git push`. If things get too tangled, it's often faster to
`git fetch origin && git reset --hard origin/main` and re-apply your
changes on top of a clean base.

## GitHub Actions workflow not showing up / stuck on "set up a workflow" screen

Means `.github/workflows/*.yml` is nested one directory too deep (e.g.
inside a `miniOS/` subfolder instead of at the true repo root). GitHub
only scans `.github/workflows/` at the repo root.

## `live-build/chroot/` (hundreds of `.deb` files) got committed to git

That directory is generated build output, not source — it should never be
tracked. Fixed with a `.gitignore` covering
`live-build/{chroot,cache,binary,.build}/` and build output files, plus
`git rm -r --cached` to untrack anything already committed.
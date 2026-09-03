# <img width="40" height="40" alt="logo" src="https://github.com/user-attachments/assets/e7185b96-6336-4a6c-8f48-a14a2e68580c" />Security

See [SECURITY.md](https://github.com/abhinavshukla91101-commits/micos/blob/main/SECURITY.md)
in the repo for the full reporting policy.

## Short version

- **Don't open a public issue for security bugs.** Use GitHub's private
  reporting: Security tab → Report a vulnerability.
- MiniOS has no server/backend of its own — it doesn't transmit your data
  anywhere. Realistic risks are local: an overbroad sudo rule, a config
  file left readable by other local users, etc.
- Specific areas worth scrutiny: the sudoers rule for `wg-quick`, OAuth
  token handling, VPN `.conf` file permissions, `pkexec` scoping,
  autologin implementation.
- Autologin into the desktop is intentional (standard for live distros —
  Ubuntu Live, Mint Live, etc. all do this) — not itself a bug to report.
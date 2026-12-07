<p align="center"><img src="docs/images/banner.svg" alt="homebrew-vpn-bypass banner" width="900"/></p>

<h1 align="center">homebrew-vpn-bypass</h1>

Homebrew tap for [VPN Bypass](https://github.com/GeiserX/VPN-Bypass), the macOS menu bar app that routes chosen domains and services around your VPN. Releases and issues live in the [VPN Bypass repository](https://github.com/GeiserX/VPN-Bypass).

## Quick start

```bash
brew tap geiserx/vpn-bypass
brew trust --cask geiserx/vpn-bypass/vpn-bypass   # Homebrew 6+ blocks the install without it
brew install --cask vpn-bypass
open -a "VPN Bypass"
```

Needs macOS 13 or later. Uninstall with `brew uninstall --cask vpn-bypass`.

## Useful tools & discounts

If you route traffic around a VPN on your Mac, these pair well with VPN Bypass:

- **[AdGuard VPN](https://adguard-vpn.com?aid=138805)** — a personal VPN with per-site exclusion lists, for private browsing on networks you do not trust.
- **[Raycast](https://raycast.com/?via=sergio-fernandez)** — a keyboard launcher for macOS, with quick access to apps, network tools and script commands; **10% off Raycast Pro**.
- **[CashPilot](https://github.com/GeiserX/CashPilot)** — another project by the same author: a self-hosted dashboard that puts idle homelab hardware to work.
- More tools and discounts across GeiserX projects: **[geiserx.github.io/referrals](https://geiserx.github.io/referrals/)**.

<sub>Some links above may be affiliate links — if you use them, the author may earn a small commission at no extra cost to you, which helps keep this project maintained. Direct support: [GitHub Sponsors](https://github.com/sponsors/geiserx) · [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).</sub>

## License

[GPL-3.0-or-later](LICENSE)

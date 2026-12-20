# 8KDVD Universal Player

Universal optical-disc player for 8KDVD, HD DVD, DVD-Video, Blu-ray/UHD,
VCD/SVCD/CVD and CBHD media — part of **HD DVD-Revived** and
**8KFLIKz** by **Snipe Group Limited**.

- Website: <https://hddvd-revived.com> · <https://8kflikz.com>
- Download builds: [Releases](../../releases) (all architectures)
- Disc catalogue data: [`disc-cache/`](disc-cache/)

## License

The player is **proprietary freeware** — see [LICENSE.txt](LICENSE.txt)
(the 8KDVD Player EULA).

- **Free to install and use**, personal or commercial (EULA §3).
- **SnipeOS** is licensed to embed, pre-install, and redistribute the
  player inside the OS (EULA §4).
- **Only Snipe Group Limited** and its projects may distribute copies
  (EULA §5).
- No modification, derivative works, or reverse engineering except as
  required by law (EULA §6).
- Releases ≤ 1.0.4 were distributed under GPL-3.0-or-later and retain
  their GPL rights.

Bundled third-party components (VLC/libVLC, libaacs, libbdplus, and the
open-source libraries compiled into the player) keep their own licenses —
see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
"8KDVD", "HD DVD-Revived", "8KFLIKz" and the logo artwork are trademarks
of Snipe Group Limited — see [TRADEMARKS.md](TRADEMARKS.md).

## Downloads

| Platform | Package |
|---|---|
| Windows 64-bit | `*-setup.exe` installer, or `*-portable.zip` |
| Debian / SnipeOS 64-bit | `*_amd64.deb` |
| Debian / SnipeOS 13D 32-bit | `*_i386.deb` |

Debian package needs `libvlc5` + `vlc-plugin-base` (installed via
`apt install ./file.deb`); `libaacs0`, `libbdplus1`, `libbluray2`,
`libdvdnav8`, `libdvdread8` and `vlc-plugin-access-extra` are
recommended for encrypted/DVD/VCD playback. The player's update check
and disc database fetch come from this repository.

## Support

- [SnipeSearch Forum](https://snipesearch.proboards.com/) — support,
  bug reports, disc reports
- [Discord](https://discord.gg/vs3eh5YhX) — community chat
- Email: <software@snipesearch.co.uk> — attach the log from
  Settings → Diagnostics → "Email error log"

## Donate

If the player is useful, donations fund drives, discs and test
hardware: **[PayPal](https://www.paypal.com/donate/?hosted_button_id=U9J63JBQHJSSA)**

---

© 2026 Snipe Group Limited · Company No.
[17158391](https://find-and-update.company-information.service.gov.uk/company/17158391)
· All rights reserved.

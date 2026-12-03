# custos

Custos is a free anti-cheat scanner for Windows. It checks a PC for traces of
cheats and reports what it found, so server staff can review a player.

**This repository only hosts the official builds.** The program's source code is
not published.

## Download

Get the latest build from the [Releases](https://github.com/dybeky/custos/releases/latest) page:

- `custos-x64.exe` — Windows on Intel/AMD (64-bit)
- `custos-arm64.exe` — Windows on ARM

Custos asks for administrator rights because many of the checks read protected
parts of Windows. The program updates itself: it checks this page, downloads the
newer build and installs it only after verifying it (see below).

## Check that a download is genuine

Every release carries:

- `SHA256SUMS` — the SHA-256 of each exe. In PowerShell:
  `Get-FileHash .\custos-x64.exe -Algorithm SHA256` and compare.
- `custos-<arch>.exe.sig` — an Ed25519 signature made with the author's release
  key. The program itself refuses to install an update whose signature does not
  verify against the key built into it.

Builds from anywhere else (mirrors, re-uploads, "cracked" or "modified" copies)
are not official and can contain anything. Download only from this page or from
https://custos.win.

## Support

Problems and questions: https://custos.win — or use "Report a problem" inside
the program.

## License

See [LICENSE](LICENSE). Custos is free to use for checking computers you are
allowed to check; it may not be modified, redistributed or reverse engineered.

# Custos

Custos is a free anti-cheat scanner for Windows. It checks a PC for traces of
cheats and reports what it found, so server staff can review a player.

**New versions are available only from the official website: https://custos.win/download**

The program's source code is not published, and this repository no longer hosts
installers.

## Download

Go to **https://custos.win/download** — free, no registration. Choose the build for
your PC:

- `custos-x64.exe` — Windows on Intel/AMD (64-bit)
- `custos-arm64.exe` — Windows on ARM

The page shows the current version, release date, file size and SHA-256.

Custos asks for administrator rights because many of the checks read protected
parts of Windows. From version 3.3.0 the program updates itself through the
official website and installs a new build only after verifying it (see below).

## Older versions and the Releases page

The releases published here (3.0.0 – 3.2.2) stay available unchanged, and they
remain under the licence terms they were released under. **No new versions are
published on this page.** If you run 3.2.2 or older, download the current version
once from https://custos.win/download; from then on updates arrive automatically.

## Check that a download is genuine

- On https://custos.win/download, compare the SHA-256 of the file in PowerShell:
  `Get-FileHash .\custos-x64.exe -Algorithm SHA256`.
- Every release is signed with an Ed25519 release key. The program itself refuses
  to install an update whose signature does not verify against the key built into
  it.

Builds from anywhere else (mirrors, re-uploads, "cracked" or "modified" copies)
are not official and can contain anything.

## Support

Problems and questions: https://custos.win — or use "Report a problem" inside
the program.

## License

See [LICENSE](LICENSE). Custos is free to use for checking computers you are
allowed to check; it may not be modified, redistributed or reverse engineered.
Versions released earlier remain subject to their original licensing terms.

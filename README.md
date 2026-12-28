# mobarust-aur

Arch Linux AUR packaging for [MobaRust](https://github.com/OthmaneBlial/MobaRust) — an open-source SSH, SFTP, RDP, and VNC desktop client built with Tauri and Rust.

## Packages

| Package | Description | Upstream Source |
| --- | --- | --- |
| [`mobarust-bin`](mobarust-bin/PKGBUILD) | Prebuilt binary release (`x86_64`, `aarch64`) | GitHub Releases (`MobaRust-*-linux-*.tar.gz`) |
| [`mobarust-git`](mobarust-git/PKGBUILD) | Built from the latest `main` commit (`x86_64`, `aarch64`) | `https://github.com/OthmaneBlial/MobaRust.git` |

## Installation

Using an AUR helper such as `yay` or `paru`:

```bash
# Prebuilt binary (fast)
yay -S mobarust-bin

# Latest git version (builds from source)
yay -S mobarust-git
```

Or manually with `makepkg`:

```bash
git clone https://aur.archlinux.org/mobarust-bin.git
cd mobarust-bin
makepkg -si
```

## Automated Updates

The [`update-aur.yml`](.github/workflows/update-aur.yml) workflow periodically checks `OthmaneBlial/MobaRust` for new releases, updates `mobarust-bin/PKGBUILD` and `mobarust-bin/.SRCINFO` using the upstream `SHA256SUMS-linux-*.txt` files, commits the changes to this repository, and (if the `AUR_SSH_PRIVATE_KEY` repository secret is configured) pushes updates to AUR.

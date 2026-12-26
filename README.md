# pa-dlna — Arch Linux packages

Arch Linux packaging for [pa-dlna](https://gitlab.com/xdegaye/pa-dlna), a
UPnP/DLNA control point that forwards PipeWire/PulseAudio streams to DLNA
media renderers. Each renderer is exposed as a regular sound sink.

Current versions:

- `python-libpulse` **0.7.1-2**
- `pa-dlna` **1.2.1-2**
- `pulseaudio-dlna` **1-3**

## Packages

| Directory | Package | Description |
|---|---|---|
| `python-libpulse/` | `python-libpulse` 0.7.1-2 | Asyncio/ctypes interface to `libpulse` (PulseAudio and PipeWire) |
| `pa-dlna/` | `pa-dlna` 1.2.1-2 | UPnP/DLNA control point and HTTP streaming server |
| `pulseaudio-dlna/` | `pulseaudio-dlna` 1-3 | Metapackage shipping the `pulseaudio-dlna.service` systemd user unit |

## Fork provenance

These packages are based on the corresponding AUR packages:

- [`pa-dlna`](https://aur.archlinux.org/packages/pa-dlna) — maintained on the
  AUR by **envolution**, with contributions from **dreieck**.
- [`python-libpulse`](https://aur.archlinux.org/packages/python-libpulse) —
  maintained on the AUR by **envolution**, with contributions from **dreieck**
  and **pika02**.
- [`pulseaudio-dlna`](https://aur.archlinux.org/packages/pulseaudio-dlna) —
  maintained on the AUR by **envolution**, originally by **Yegorius**,
  **ZaZam** and **Daniel M. Capella**.

The upstream project is written by **Xavier de Gaye**. Many thanks to the AUR
maintainers and to the upstream author.

This fork is maintained by **Miroslav Pavleski** <miroslav@pavleski.net> and is
published through the [ArchPackages pacman repository](https://archpackages.github.io/archrepo/)
([source](https://github.com/ArchPackages/archrepo)).

Related project: [ArchPackages/pipewire-raop](https://github.com/ArchPackages/pipewire-raop)
builds the PipeWire RAOP/AirPlay modules for the same receiver setup.

## Why this fork

- The AUR was still at `pa-dlna` 1.1 and `python-libpulse` 0.7, which do not
  build on current Arch: both declare `flit_core <4` while Arch ships
  `python-flit-core` 4.x, and `pa-dlna` 1.1 fails its `test_defaultconfig`
  test on Python 3.14 because ConfigParser rejects `:` in the comment option
  names written by `--dump-default`. Upstream 1.2.1 fixes Python 3.14 and
  drops the `flit_core` upper bound; `python-libpulse` 0.7.1 does the same for
  its build.
- The three packages are kept in one repository so the
  [ArchPackages repository](https://github.com/ArchPackages/archrepo) can build
  the whole stack from pinned upstream tags without depending on a moving AUR
  clone.
- No patches are applied; packaging follows the AUR recipes apart from the
  version bump and maintainer headers.

## Supply-chain verification

- Sources come only from the official upstream GitLab projects
  <https://gitlab.com/xdegaye/pa-dlna> and
  <https://gitlab.com/xdegaye/libpulse>, pinned to release tags.
- `pa-dlna` 1.2.1 was imported by reviewing the upstream changes since the
  audited 1.1 tag: they are limited to the Python 3.14/ConfigParser fix,
  flit_core metadata, a race-condition fix when a device is closed and
  rediscovered, and closing devices after streaming connection errors.
  Tag `1.2.1` points at commit `1cd08984c207bb6cdd99ea481ecc4b567c7cf6fd`.
- `python-libpulse` 0.7.1 changes only the version, a PipeWire test skip and
  the `flit_core` requirement. Tag `0.7.1` points at commit
  `cc042b0506f9ba74c0fae22667d3594cb9b0b5f2`.
- The new tag checksums were regenerated with makepkg (SHA-256 of the tag's
  `git archive`); the older 1.1 and 0.7 tag checksums were independently
  reproduced the same way.
- Build and test in dependency order:

```bash
(cd python-libpulse && makepkg -f)
(cd pa-dlna && makepkg -f)
(cd pulseaudio-dlna && makepkg -f)
```

Install the resulting packages with `sudo pacman -U <package>.pkg.tar.zst`.
After installing, enable the service with:

```bash
systemctl --user enable --now pulseaudio-dlna.service
```

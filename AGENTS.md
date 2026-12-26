# AGENTS.md

## Supply-chain checks for AUR updates

This repository bundles three related AUR forks: `python-libpulse`, `pa-dlna`
and `pulseaudio-dlna`. The first two build from the official upstream GitLab
projects <https://gitlab.com/xdegaye/libpulse> and
<https://gitlab.com/xdegaye/pa-dlna>; `pulseaudio-dlna` only ships a systemd
user unit and an informational `.install` script.

Before importing an AUR update or pushing packaging changes:

- Review the AUR git history and the upstream diffs since the previously
  verified tag, not just the latest snapshot. Treat unexplained changes to
  source URLs, checksums, dependencies, subprocess calls, network access or
  `prepare()` / `package()` logic as a red flag.
- Confirm the source URLs still point at the official
  `gitlab.com/xdegaye/pa-dlna` and `gitlab.com/xdegaye/libpulse` projects, not
  a fork, personal mirror or lookalike domain.
- Check that the release tag is an annotated tag pointing at the expected
  commit, regenerate `sha256sums` with makepkg (it hashes the tag's
  `git archive`) and never accept an AUR checksum change without that check.
- Inspect non-PKGBUILD files for shell hooks, network access, obfuscation or
  unexpected executables. The `pulseaudio-dlna` unit runs
  `/usr/bin/pa-dlna --loglevel warning` as a user service.
- Regenerate `.SRCINFO` with `makepkg --printsrcinfo > .SRCINFO`; do not
  hand-edit it. Bump `pkgrel` for every package change.
- Do not commit `src/`, `pkg/`, `out/`, source tarballs or `*.pkg.tar.zst`.
- Record the verified tag and commit hashes in the commit message or
  `README.md`.

## Layout and build order

- `python-libpulse/` — `python-libpulse` (AUR fork, provides `libpulse` Python
  module used by `pa-dlna`).
- `pa-dlna/` — `pa-dlna` (AUR fork; tests require `python-libpulse`).
- `pulseaudio-dlna/` — metapackage with `pulseaudio-dlna.service` and
  `pulseaudio-dlna.install`.

Build in dependency order:

```bash
(cd python-libpulse && makepkg -f)
(cd pa-dlna && makepkg -f)
(cd pulseaudio-dlna && makepkg -f)
```

## Verified versions

- `pa-dlna` 1.2.1 — tag `1.2.1` → commit
  `1cd08984c207bb6cdd99ea481ecc4b567c7cf6fd`
- `python-libpulse` 0.7.1 — tag `0.7.1` → commit
  `cc042b0506f9ba74c0fae22667d3594cb9b0b5f2`
- `pulseaudio-dlna` 1-3 — unchanged from the AUR meta package (service unit
  SHA-256 `7dc9b30725ad9285605d21dbf9ddafc4ce85d222622c4b049bc8b407b44ed890`)

## Build notes

- `pa-dlna` 1.2.1 and `python-libpulse` 0.7.1 accept `python-flit-core` 4.x,
  so no workaround is needed with current Arch packages.
- `pa-dlna`'s test suite runs the encoder/HTTP/UPnP tests locally; it needs
  `python-pytest` and skips tests requiring a running PulseAudio/PipeWire
  server when none is available.
- `pa-dlna` 2.0 adds an `h11` dependency and rewrites the HTTP/1.1 handling;
  review that diff separately before moving past the 1.2.x series.

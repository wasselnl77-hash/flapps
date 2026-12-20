# flapps

The FreeLFS applications: small desktop programs in C on one toolkit.

Part of [FreeLFS](https://github.com/wasselnl77-hash/freelfs), an independent Linux distribution that ended in December 2026. This repository holds the code on its own,
with its history, for anyone who wants to use it or carry it on. The copy in the FreeLFS repository stays as it was in the last release.

## What is in here

| Folder | What |
|---|---|
| `fledit` | text editor |
| `flfiles` | file manager |
| `flterm` | terminal |
| `flview` | images |
| `flmusic` | music |
| `flpdf` | PDF |
| `flvideo` | videos |
| `flarchive` | archives |
| `flgm` | task manager |
| `flhw` | hardware and drivers |
| `flpackages` | packages (flpkg) |
| `flstore` | software store |
| `flupdate` | update notifier |

## Build

Needs:

- `flui` (our toolkit): build and install [flui](https://github.com/wasselnl77-hash/flui) first.
- libjpeg, libpng, libarchive, GStreamer, mpv, MuPDF, zlib

```sh
for d in */; do make -C "$d"; done
```

Builds in a clean Fedora 45 container, except flpdf, which does not link against Fedora's MuPDF. (Tested 2026-12-20.)

Most folders have their own README.

## State

Nobody maintains this full time. Issues and pull requests are welcome; if you want to take it over, open an issue.

## License

Apache License 2.0. Keep the [NOTICE](NOTICE) file if you redistribute it.

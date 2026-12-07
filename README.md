# GexoPlayer's libmpv for Windows: LGPL, with astats

This is [media-kit/libmpv-win32-audio-build](https://github.com/media-kit/libmpv-win32-audio-build)
(commit `2224949`) with the audio filter whitelist widened so that the build
contains the filters GexoPlayer's analyser uses, and with mpv pinned to a
release so the same source produces the same DLL.

It builds a `libmpv-2.dll` for Windows x64 that we can ship. It is **LGPL v3**:
no GPL-only component and nothing nonfree is enabled.

## Why this exists

media_kit's own Windows libmpv is audio-only and deliberately small: 11 audio
filters, and `astats` is not one of them. Measured on the shipped DLL with
`strings`: `equalizer`, `anull`, `aresample`, `volume` - no `astats`. Without
`astats` there is no level meter and no honest spectrum, because the player has
nothing that measures the signal.

A full mpv build (shinchiro's `mpv-dev` archives, for example) does carry them,
but it is built with `--enable-gpl --enable-nonfree`, which we cannot ship. So
the engine has to come from here: this build script, GPL off, filters on.

## What changed, and why

Two files, one commit each way:

- `packages/ffmpeg.cmake` - after `--enable-filter=equalizer`, one more:

      --enable-filter=astats        the level meter's measurement

  `astats` is what the player reads: the meter sets a chain of
  `@gxlvl:lavfi=[astats=metadata=1:reset=1:length=0.05]` and reads
  `af-metadata/gxlvl/lavfi.astats.Overall.Peak_level` back. Nothing else is
  enabled, because nothing else is drawn: `showwaves`, `showspectrum`,
  `showfreqs`, `avectorscope`, `showvolume` and `ebur128` are all LGPL and all
  absent from this build on purpose. A filter in the binary that no part of the
  player uses is dead weight, and whoever wants one should be able to say what
  draws it.

  `af_astats.c` carries the LGPL header, and FFmpeg's own `configure` gates 34
  filters behind GPL (`_filter_deps=... gpl`); `astats` is not one of them. The
  `--disable-gpl --disable-nonfree --enable-version3` lines above are untouched,
  so the licence of the output does not change.

- `packages/mpv.cmake` - `GIT_TAG 818ce7c51a6b9179307950e919983e0909942098`
  (mpv v0.37.0). Upstream has no `GIT_TAG` for mpv at all, so it builds whatever
  master was that day. A binary we ship has to be reproducible from the source we
  publish, so the pin is part of the change.

## Pins

| what | pin |
| --- | --- |
| base | `media-kit/libmpv-win32-audio-build` @ `2224949` |
| FFmpeg | `ea3d24bbe3c58b171e55fe2151fc7ffaca3ab3d2` (already in `packages/ffmpeg.cmake`) |
| mpv | `818ce7c51a6b9179307950e919983e0909942098` (v0.37.0) |

## Licence

`--disable-gpl --disable-nonfree --enable-version3` in the FFmpeg configure and
`-Dgpl=false` in mpv's meson setup. The result is an LGPL v3 `libmpv-2.dll`.

## Is the build good?

A build that plays audio but cannot measure it is not finished, so the test is
not "it loads". The check is: play a tone through an `astats` chain and read
`af-metadata/astats/lavfi.astats.Overall.RMS_level` back as a number. A tone at
half scale should land near -6 dBFS, not silence and not clipping. GexoPlayer's
repo carries that probe as `tool/astats_smoke.dart`, which runs on Windows and
exits non-zero when the filter is missing.

Build instructions are the ones in the upstream project (CMake plus a cross
toolchain); this repo changes two package files and adds no new build steps.

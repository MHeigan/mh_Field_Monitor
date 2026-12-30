# Changelog -- mh_Field_Monitor & Recorder

All notable changes are listed here. Versions follow `MAJOR.MINOR.PATCH`.

## [1.5.2] - 2026-12-30

First public release.

### Monitor (free)
- Live preview from DirectShow capture devices, with real device names and the
  capture modes each device reports. Short signal dropouts are ridden through.
- Full SMPTE EG 1-1990 test bars, and video file playback at the clip's own frame rate.
- Focus peaking, zebra and false colour.
- Safe area, thirds, centre cross, aspect markers, anamorphic desqueeze and flip.
- Waveform (Luma / RGB Parade), vectorscope with 75% and 100% targets and skin-tone
  line, histogram, and a stereo audio meter with peak hold and clip marker.
- PNG snapshots, clean or with overlays.

### Recording (licensed)
- H.264 in MP4 or MOV, and ProRes 422 Proxy, LT, 422 and HQ, with audio.
- Files are converted to BT.709 video range and colour-tagged.
- Recording stops with a clear message if the encoder cannot continue, for example
  when the disk is full.

### 3D LUT preview (licensed)
- .cube LUTs (3D and 1D) applied live with adjustable intensity.
- The scopes can read the camera signal or the graded image.

### Licensing and updates
- Help -> Install License checks a licence file before installing it, so a wrong file
  never replaces a working licence.
- Help -> Check for Updates tells you when a new version is out. An optional quiet
  check runs at start, at most once a day. Nothing is downloaded or installed
  automatically.

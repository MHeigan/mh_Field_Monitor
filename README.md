# mh_Field_Monitor & Recorder v1.5.2

A field monitor and recorder for any HDMI -> USB capture feed on Windows. All
monitoring features are **free**; video recording and 3D LUT preview need a licence.

[Download the latest release](https://github.com/MHeigan/mh_Field_Monitor/releases/latest)

## Features

**Free**
- Live HDMI -> USB capture from any DirectShow-compatible capture dongle
- Focus peaking with adjustable colour and sensitivity
- Zebra (50-100%) and false colour with an eight-zone legend
- Framing guides: safe area, thirds, centre cross, aspect markers (2.39:1 to 1:1)
- Anamorphic desqueeze (1.33x / 1.5x / 2.0x), horizontal and vertical flip
- Waveform: Luma or side-by-side RGB Parade
- Vectorscope: 75% and 100% bar targets, -I / +Q markers, skin-tone line
- RGB + luma histogram, and a stereo audio meter with peak hold and clip marker
- SMPTE EG 1-1990 test bars, and video file playback at the clip's own frame rate
- PNG snapshots, clean or with overlays (S key)
- Real device names and the capture modes each device reports
- Help -> Check for Updates tells you when a new version is out

**Licensed (Individual or Trial)**
- Recording to H.264 (MP4 / MOV) or ProRes 422 Proxy, LT, 422 and HQ (10-bit 4:2:2)
- BT.709 video range, colour-tagged files
- Clean feed or with overlays, with audio (PCM for ProRes, AAC for H.264)
- Each take is checked: "Saved" means the file finished cleanly
- 3D LUT preview (.cube, 3D and 1D) with adjustable intensity and graded-image scopes

## What's in the zip

```
mh_Field_Monitor_Win_x64_v1_5_2.exe      Signed application
mh_Field_Monitor_v1_5_2_User_Manual.pdf  User manual
License_Agreement.pdf                    End-user licence agreement
License.txt                              Licence summary
README.txt                               Quick-start reference
THIRD_PARTY_NOTICES.txt                  Open-source licence notices
SHA256SUMS.txt, release_manifest.cat     Checksums and signed catalogue
manifest.json, release_info.txt          Release manifest
_internal\ + hidden files                Runtime files, do not modify
ffmpeg\                                  Bundled FFmpeg and its licence
```

No installer: unzip and run the exe.

## System requirements

| Item | Requirement |
|---|---|
| OS | Windows 10 64-bit or later |
| Capture device | Any USB dongle with DirectShow / UVC support |
| USB | USB 2.0 minimum; USB 3.0 recommended for 1080p |
| Storage | SSD recommended for ProRes 422 / HQ |
| Runtime | None -- no Python required |

## Supported formats

Record: MP4 (H.264), MOV (H.264), MOV (ProRes 422 Proxy / LT / 422 / HQ). Open:
MP4, MOV, MKV, AVI, MXF. Stills: PNG. LUTs: .cube.

## Licensing

| Tier | Price | Features | Term |
|---|---|---|---|
| Free | -- | Monitor, overlays, scopes, audio meter, snapshots | No limit |
| Individual | USD 25 | + recording and 3D LUT preview, one computer | Perpetual |
| Trial | -- | + recording and 3D LUT preview | 7 days from issue |

Request a licence with **Help -> Register / Activate**, or through the
[contact page](https://anti-matter-3d.com/contact/), and include the MAC address
shown in **Help -> License Information**. Install the file you receive with
**Help -> Install License**. Terms: [LICENSE.md](LICENSE.md) and
`License_Agreement.pdf`.

## Security and privacy

- Signed with a Certum code signing certificate, RFC 3161 timestamped.
- Submitted to Microsoft WDSI and VirusTotal before release.
- `SHA256SUMS.txt` and the signed `release_manifest.cat` cover the files in the zip.
- No telemetry. The optional update check reads this repository's public releases
  page, sends nothing about you, and never downloads or installs anything.

## Keyboard shortcuts

| Key | Action |
|---|---|
| S | Save snapshot |
| Ctrl+Q | Exit |

## Trademarks

Microsoft, Windows, DirectShow and Media Foundation; Apple and ProRes; and Adobe
are trademarks of their respective owners. This is an independent product, not
affiliated with, endorsed by, or sponsored by any of them.

More tools: [anti-matter-3d.com/tools/](https://anti-matter-3d.com/tools/)

(C) 2026 Martin P. Heigan -- mh_vfx_tools

# Audio formats

The Hub announces what it is receiving in `02 90` (text). In Direct mode it is just the format; in other modes it is the mode with the format in brackets, e.g. `Dolby Music (PCM 2.0)`.

## Seen
| Source | `02 90` |
|---|---|
| Nothing connected | `No Signal` |
| Stereo PCM | `PCM 2.0` |
| Dolby Digital | `Dolby Digital` |
| DTS | `DTS` |
| Blu‑ray, Dolby TrueHD Atmos track | `Dolby Atmos` |
| Blu‑ray, DTS‑HD Master Audio track | `DTS-HD MSTR` |

Not seen yet (no disc to test): TrueHD without Atmos, Dolby Digital Plus, DTS:X. When switching tracks there are 4–5 s of `No Signal`.

## Per mode, with Dolby Atmos (4K disc over HDMI)
| Mode | `02 90` |
|---|---|
| Direct | Dolby Atmos |
| Auto Select, Dolby Movie | Dolby Movie (Dolby Atmos) |
| Dolby Music | Dolby Music (Dolby Atmos) |
| DTS | DTS neural:X (Dolby Atmos) — lower‑case *n* |
| Night | Dolby Movie Night (Dolby Atmos) |
| Stereo | Stereo (the format is not shown) |

## Per mode, with DTS
Direct `DTS` · Auto and Movie `Dolby Movie (DTS)` · Stereo `Stereo` · DTS `DTS` · Night `Dolby Movie Night (DTS)`.

## Streaming input (UPnP straight to the Hub)
Not useful for surround: MP3 and WAV play; AC3, E‑AC3 and DTS stay at 0:00 although `GetProtocolInfo` lists them. PCM 5.1, and AC3/DTS packed into WAV (IEC 61937), always come out as `PCM 2.0`. Google Cast was not tested.

## Testing without menus
A network Blu‑ray player with a UPnP renderer (we used a Panasonic UB820 on HDMI) can play test files: `SetAVTransportURI` + `Play`, with the file on an HTTP server that supports `Range`. If it answers *Transport is locked* (705) it is in standby; Wake‑on‑LAN wakes it in under 25 s. HDMI takes about 7 s to lock, so use clips of 30 s or more. The player passed DTS and Dolby Digital this way, but not TrueHD or DTS‑HD from files: for those we used a disc.

Sample files: https://samples.ffmpeg.org/A-codecs/

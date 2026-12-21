# Commands (port 50006)

Frames are written as **payload only** (class, code, data). Add length and checksum as in [[Control protocol]].

**Status:** ✅ written from our side and confirmed by the Hub · 👁 only read · 📷 seen from Platin Harmony, not repeated by us.

## Power ✅
| | Payload | Answer |
|---|---|---|
| Read | `02 0d` | `02 0e <0/1>` |
| Off / on | `02 0f 00` / `02 0f 01` | `02 0e …` at once |

HDMI‑CEC with a projector on the HDMI output (tested on one setup):
- Turning the Hub **on** with `02 0f 01` also turns the **projector on**.
- Turning the projector **off** with its own remote turns the **Hub off** within about a second.
- Turning the Hub **off** with `02 0f 00` does **not** turn the projector off.

So "Hub on" means the projector is on, but "Hub off" says nothing about the projector. Google Home did not notice that the Hub was off, and its own "on" did not wake it.

## Inputs ✅
| | Payload |
|---|---|
| List and current input | `02 01` → JSON |
| Select | `02 03 <ix>` |

Inputs on the X: HDMI1–3, eARC, LINE, OPT1, OPT2, Bluetooth, Streaming. Use `<ix>` as given in the `02 01` JSON. The sound mode stays the same when you change input.

## Sound mode ✅
Read `02 92`. Set `02 91 <mode>`. The Hub answers `02 92 <mode>` at once and sends the mode name in `02 90` a second or two later.

| Mode | Name in the app | Full frame | `02 90` with PCM 2.0 |
|---|---|---|---|
| `00` | Direct | `00 04 93 02 91 00` | PCM 2.0 |
| `01` | Auto Select | `00 04 94 02 91 01` | Dolby Movie |
| `02` | Stereo | `00 04 95 02 91 02` | Stereo |
| `03` | Dolby Music | `00 04 96 02 91 03` | Dolby Music |
| `04` | Dolby Movie | `00 04 97 02 91 04` | Dolby Movie |
| `05` | DTS | `00 04 98 02 91 05` | DTS Neural:X |
| `06` | Night Mode | `00 04 99 02 91 06` | Dolby Movie Night |

## Volume per input ✅
`02 7f 01 3a 03 <ix> <free> <vol>`; the Hub answers `02 7f 02 3a 03 <ix> <free> <vol>`.

- `<ix>`: input, as in `02 01`.
- `<free>`: `01` free (the remote keeps working: **use this**), `00` locked (the app says "Volume is locked on this input").
- `<vol>`: 0–100. `00` works as mute.
- Platin Harmony's slider follows the new value.
- **Reading is unreliable**: `02 7d 00 3a 01 <ix>` returns the last value written this way, not the real volume after using the remote.
- Volume up/down and mute **with the Hub's remote produce nothing on port 50006 and no UPnP event**: `RenderingControl` events always say `Volume 0`, `VolumeDB -15360`. The real volume only travels on the encrypted [[Port 7777]], so it cannot be read from the open side.
- UPnP `RenderingControl` `SetVolume` returns 200 but changes nothing on eARC, and `GetVolume` stays fixed. Google Cast reports a fixed 78 %. Volume changes sent from Google Home to a projector over HDMI‑CEC did not reach the Hub.

## Fine settings ✅
| Setting | Write | Values |
|---|---|---|
| Lip sync, per input | `02 7f 01 0d 02 <ix> <n>` | n × 10 ms, 0–200 ms |
| Offset gain, per input | `02 7f 01 38 02 <ix> <n>` | 15 = 0 dB, 1 dB steps (tested 5–25) |
| Sub level, per group | `02 7f 01 3c 02 <group> <n>` | 30 = 0 dB, 0.5 dB steps (tested 10–50) |
| Level, per speaker | `02 7f 01 2c 02 <channel> <n>` | 30 = 0 dB, 0.5 dB steps (tested 10–50) |
| Distance, per speaker | `02 7f 01 28 03 <channel> 00 <n>` | n × 10 cm, 0–10 m. Read with `02 7f 00 28 01 <channel>` |
| Test tone | `02 85 01 <channel> <1/0>` | Plays until you send `0` |
| Max volume | `02 8c <n>`, read `02 8b` | 50–100 in steps of 5 |
| On‑screen bar | `02 95 <n>`, read `02 96` | `00` on, `01` auto, `02` off |

- Channels: `01` front left, `02` centre, `03` subwoofer, `05` surround left, `08` surround right, `09` front right.
- Groups: `01` front, `02` centre, `03` LFE, `05` surround.
- Lip sync and distances survive turning the Hub off and on.
- Distance, level and EQ belong to the **channel**, not to the physical speaker.

## Crossovers ✅
| | Write | Read | Values |
|---|---|---|---|
| High pass, per group | `02 7f 01 2a 02 <group> <Hz>` | `02 7d 00 2a 01 <group>` | 0 = flat, 40–200 in steps of 10 |
| Low pass to the sub, per group | `02 7f 01 3b 02 <group> <Hz>` | `02 7d 00 3b 01 <group>` | 0 = flat, 1 = off, else Hz |
| Frequency lock | `02 7f 01 3e 01 <n>` | `02 7d 00 3e` | 1 = open (recalculated when pairing again), 0 = kept (from the app's help, not checked) |

## Speakers ✅
| | Payload | Notes |
|---|---|---|
| Paired speakers | `02 7d 00 17 00` | One frame each: `02 7e 02 17 <len> <no> <channel> <MAC, 5 bytes> <version, 03 d0 = 208.3> <name len> <name>`; ends with `02 7e 02 00 00` |
| Move a speaker to a channel | `02 7f 01 20 02 <no> <channel>` | **Does not swap**: the speaker already on that channel stays there and the old place is left empty, so send both moves. No answer; the list does not answer for about 5 s |
| Tone by list number 📷 | `02 85 00 <no> <1/0>` | Sent by the app while dragging |
| Layout ✅ | Read `02 7d 00 37`, write `02 7f 01 37 01 <n>` | Answer `02 7f 02 37 01 <n>`, followed by the `08 08` EQ JSON with the new channels. See the table below |

The list says which speakers are **paired**, not which are switched on: it is the same with the Hub in standby. Maximum is 8 channels (7.1 or 5.1.2).

### Speaker layouts
`<n>` is the position in Platin Harmony's list, counting from 0:

| n | Layout | n | Layout | n | Layout | n | Layout |
|---|---|---|---|---|---|---|---|
| `00` | 2.0 | `04` | 3.0.2 | `08` | 4.0.2 | `0c` | 5.0.2 |
| `01` | 2.1 | `05` | 3.1.2 | `09` | 4.1.2 | `0d` | 5.1.2 |
| `02` | 3.0 | `06` | 4.0 | `0a` | 5.0 | `0e` | 7.0 |
| `03` | 3.1 | `07` | 4.1 | `0b` | 5.1 | `0f` | 7.1 |

- Tested: 5.1 → 5.1.2 (`0d`) from Platin Harmony and back to 5.1 (`0b`) from our side. Harmony followed at once, and speakers, crossovers, volumes per input and EQ curves were identical before and after.
- Height channels in 5.1.2: **14 and 15** (EQ curves 10 and 9). The 7.x rear channels were not checked.
- Only `0b` and `0d` were written; the other values follow the list order.

## Speaker EQ ✅
| | Payload | Notes |
|---|---|---|
| Curves | `08 08` | JSON. EQ1 = FL, EQ2 = FR, EQ3 = centre, EQ4 = sub, EQ5 = SL, EQ6 = SR; `status` 1 = on |
| Curve on / off | `03 04 <EQ> <1/0>` | Answers with the JSON |
| Read a curve's filters | `08 04 00 <EQ> 00` | One `08 04 02 <EQ> <filter> 09 …` per filter; no answer if empty |
| Write a filter | `08 01 01 <EQ> <filter, from 0> 1d <5 × 4‑byte coefficients> <type> 01 <f/100> <f%100> <Q int> <Q hundredths> <dB> 00 02` | Writing an existing number replaces it |
| Delete a filter | `08 06 01 <EQ> <filter> 02 00` | Answers `08 06 02 …`; the others keep their numbers |
| Headroom 📷 | `07 0d <EQ> <dB>` | Sent by the app after every change: the highest positive gain of the curve (0 if it only cuts). No answer |
| Room EQ | `07 01 <group> <1/0>`, read `07 02 <group>` | State is the second data byte of `07 03` |

- **Types:** `07` peaking, `06` low shelf, `05` high shelf, `02` high pass 12 dB, `01` high pass 6 dB, `04` low pass 2nd order, `03` low pass 1st order. Without Q or gain send `ff ff`; shelves use Q 1. Negative gain is two's complement (−4 = `fc`).
- **The Hub does no maths.** The phone computes the coefficients at **96 kHz**, signed **8.24** fixed point, in the order `b2 b1 b0 -a2 -a1` (a0 = 1). RBJ cookbook formulas; shelves with slope S = 1; 6 dB filters bilinear with `K = tan(w/2)`. Our results matched all eight captured filters within ±2 units. See [`HubFilter.kt`](https://github.com/CactusRitter/Cehome/blob/main/app/src/main/java/com/cehome/app/hub/HubFilter.kt).
- Gains are whole dB only: with 4.5, 2.5 or 1.5 dB the app sent nothing.

## Information 👁
| | Answer |
|---|---|
| Incoming format | `02 90` + text (see [[Audio formats]]) |
| Versions | `02 89` + JSON: `ls9` (streaming), `mcu` (system), `dsp`, `osd`, `sumt` (WiSA), `dt` (build date), MAC |
| Remote | `03 07` + JSON: `connect`, `version`, `battery` (battery said 0 while connected: don't trust it) |
| Manual EQ groups | `08 08` |

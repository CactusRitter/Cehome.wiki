# Platin Surround Hub X — open control notes

These pages describe how to control a **Platin Surround Hub X** (WiSA, Libre Wireless **LS10** module) over the home network, using only its **open, unencrypted** interfaces. As far as we know, nothing like this had been published for the X before.

Everything here was found by watching what Platin's own app (*Platin Harmony*) sends on the open control port and then repeating it, on one Hub X. Each command is marked with how sure we are. The Android app [Cehome](https://github.com/CactusRitter/Cehome) uses all of it; see [`HubProtocol.kt`](https://github.com/CactusRitter/Cehome/blob/main/app/src/main/java/com/cehome/app/hub/HubProtocol.kt) for working code.

## Pages
- [[Control protocol]]: finding the Hub, the frame format on TCP port 50006, and the rules to stay safe.
- [[Commands]]: power, inputs, sound modes, volume per input, lip sync, gains, levels, distances, test tone, crossovers, speaker EQ, speaker list, speaker layout and more.
- [[Audio formats]]: what the Hub reports as incoming format, and what we saw with Dolby Atmos, DTS‑HD MA and Dolby Digital.
- [[Port 7777]]: the encrypted channel, seen from outside: TLS 1.2 with client certificates, what travels on it, and why the real volume is there.
- [[Firmware and limits]]: the firmware we tested on, what is not known, and what we deliberately did not touch.

## Tested on
| | |
|---|---|
| Hub | Platin Surround Hub X, LS10 module |
| Firmware | `eng.C4A.3694.6055.1` (system 6.55, streaming 3694, DSP 2.06, OSD 1.06, WiSA 208.2) |
| Speakers | 5.1: five Platin MW20 and one MW Sub |
| Date | December 2026 |

Other firmware versions or hubs (Surround Hub, Stereo Hub HT) may differ. If you try something on yours, please open an issue in the repository and tell us what happened.

## What we did **not** use
- The **encrypted channel (port 7777)**. It needs a client certificate signed by Libre Wireless, which ships inside Platin's app. We did not extract or use it; we only looked at it from outside (see [[Port 7777]]).
- No port scans, no guessed commands. Every frame here was first seen coming from Platin's app.

## Disclaimer
Not affiliated with Platin Audio, WiSA or Libre Wireless. Use at your own risk: some commands change stored settings (EQ filters, speaker placement, distances). Write down your values before changing them.

## Thanks
[drsound/aiolibresync](https://github.com/drsound/aiolibresync) (MIT) documents the same family of commands for other Libre hubs, and the owner reports in [ha-libresync#2](https://github.com/drsound/ha-libresync/issues/2) and [#3](https://github.com/drsound/ha-libresync/issues/3) were the starting point.

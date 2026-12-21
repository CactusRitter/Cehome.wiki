# Firmware and limits

## Firmware
- Tested on `eng.C4A.3694.6055.1`: system 6.55, streaming 3694. As of December 2026 this was the latest Platin had announced for the X (6.55, April 2026, added Qobuz Connect). There is no public changelog.
- The Hub updates itself over the internet when idle (usually within about 4 hours). Removing power for about 15 seconds makes it check again. Don't power it off while it updates.
- Platin publishes no firmware files or downgrade path for the hubs. The USB `.bin` method Platin publishes is **only for the SW‑150 subwoofer**: don't use it on a hub, even though the hub has a SERVICE port.
- Updates seem to go through the encrypted 7777 channel, not 50006 (from `aiolibresync`, on another hub).

## Not known
- The channel numbers for the 7.x rear speakers (heights in 5.1.2 are 14 and 15; see [[Commands#speaker-layouts]]).
- How to read the real volume after using the remote: it only travels on [[Port 7777]].
- Whether the remote respects the max volume setting.
- Whether the speaker list changes when one speaker is unplugged.
- Whether the frequency lock really keeps crossovers when pairing again.

## Left alone on purpose
- **Port 7777** (encrypted, needs a client certificate signed by Libre Wireless; see [[Port 7777]]). The official Home Assistant `libresync` integration works with the Platin Stereo Hub, but says LS10 hubs reject its connection on 7777.
- `08 02` (EQ settings of other hubs): can overwrite settings.
- Room EQ measurement (needs Platin's iPhone app), firmware updates, pairing and factory reset: use Platin Harmony.

## Sources
- https://github.com/drsound/aiolibresync (`docs/commands.md`, branch `phase-6-new-generation-hubs` for LS10)
- https://github.com/drsound/ha-libresync/issues/2 · https://github.com/drsound/ha-libresync/issues/3
- Surround Hub X manual: https://www.system-audio.com/wp-content/uploads/2026/03/Surround-Hub-X-User-Manual-.pdf
- Platin documentation: https://www.platinaudio.com/pages/platin-product-documentation

# Control protocol

## Finding the Hub
- **SSDP**: send an `M-SEARCH` for `urn:schemas-upnp-org:device:MediaRenderer:1` to `239.255.255.250:1900`. Read the `LOCATION` description (plain HTTP) and keep the device whose `<manufacturer>` is `Platin` and whose `<modelName>` starts with `Surround Hub`. `<friendlyName>` is the name the user gave it.
- Neither the IP address nor the UPnP UDN is stable (on a Stereo Hub HT the UDN changed after a power cut). Find it again each time instead of saving the address.

## Port 50006 (TCP, plain)
Open a TCP connection to port **50006**. Every frame, in both directions, is:

```
length (2 bytes, big endian) | checksum (1 byte) | class | code | data...
```

- `length` counts everything after it: checksum + class + code + data.
- `checksum` is the sum of class, code and data, modulo 256.
- Example, *read power*: class `02`, code `0d` → `00 03 0f 02 0d`.
- Example, *volume 9 on eARC, unlocked*: payload `02 7f 01 3a 03 03 01 09` → checksum `cc` → `00 09 cc 02 7f 01 3a 03 03 01 09`.

```kotlin
fun frame(vararg payload: Int): ByteArray {
    val size = payload.size + 1
    return byteArrayOf((size shr 8).toByte(), size.toByte(), payload.sum().toByte()) +
        ByteArray(payload.size) { payload[it].toByte() }
}
```

## How it behaves
- Answers go to **every** connected client, not only the one that asked. Changes made with the remote or another app are announced too (power is the exception, see below).
- The Hub **answers while in standby**, and reading does not wake it up.
- Just after power on it can take about 10 s before it answers anything else.
- It **drops requests** if you send many quickly (about 30 in 80 ms lost some). Wait for each answer and resend any that is missing.
- Most settings use one shape: read with `02 7d 00 <param> 01 <id>`, write with `02 7f 01 <param> <n> <id> <value>`, and the Hub answers `02 7f 02 <param> …` with the same shape as the write.
- Turning the Hub off with the remote is **not announced**: ask (`02 0d`) to know.
- Volume is **not** readable reliably (see [[Commands#volume-per-input]]).

## Rules we followed
- Only frames first seen from Platin Harmony. Never invent frames.
- **Never send `08 02`** with a last byte other than `02`: it overwrites the EQ settings. We never use `08 02` at all on the X.
- Never send `02 91` (sound mode) without the mode byte: it resets to Direct.
- Never send `3c` (sub level) with group `ff`.
- Always stop a test tone (`… 0`) after starting it.
- Capture tip: with PCAPdroid on Android, open Platin Harmony first, wait until it shows the Hub, then start the capture and enter the Hub. With the capture running from the start, the app does not find the Hub.

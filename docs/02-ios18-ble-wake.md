# 2. iOS 18 keeps its AWDL radio asleep until poked over BLE

## The mystery

On an iPhone running iOS 18, with AirDrop set to *Everyone for 10 Minutes*,
unlocked, share sheet open, sitting 30 cm from the laptop:

**Zero AWDL frames on any channel.** Not on 6/11/36/40/44/48/52/100/132/149/
153/157/161 — fourteen channels, unfiltered captures, 5 s dwell each. The
capture path itself was verified healthy in the same runs (hundreds of
beacons and control frames from the local AP on the same interfaces).

Meanwhile the phone's Bluetooth *was* active: a passive BLE listener saw
Apple Continuity adverts (company `0x004C`, type `0x05`) from the phone
every ~10 s at -47 dBm. The phone was awake, discoverable, and completely
silent on Wi-Fi.

Every standard tool (OWl sweeps, `airdrop.sh` layer-0, raw tcpdump) reported
"The phone is not advertising." It was not lying.

## The unlock

Broadcasting an Apple Continuity **AirDrop** BLE advertisement (message type
`0x05`) from the Linux machine's Bluetooth controller wakes the phone's AWDL
interface. This follows the mechanism documented in Stute et al., "A Billion
Open Interfaces…" (USENIX Security '19): a receiver discoverable by
*everyone* activates AWDL upon hearing a well-formed AirDrop advert, without
any contact hash match.

After registering one advert (e.g. via `btmgmt`, payload format documented in
[jedbillyb/airdrop-mt7921](https://github.com/jedbillyb/airdrop-mt7921)):

- **Phone heard: pass in 0 s** (owly test-card) — instant
- The phone floods vendor-action frames (AWDL presence) on channels 6 and 149
- An AWDL peer appears with a full channel sequence, e.g.:

```
149,149,149,0,0,0,0,149,6,149,149,149,0,0,0,149
```

(dominated by 149, one slot on 6, the rest absent — consistent with the
phone's Wi-Fi being on 5 GHz)

## Operational findings

1. **The advert silently vanishes.** The controller can drop registered
   advertising instances without any error. A guard loop that re-checks
   `ble-adv-count` every ~15 s and re-registers is mandatory; without it the
   phone falls back asleep mid-experiment and results become flaky.
2. **The wake window is short.** The phone stayed responsive for roughly a
   minute per wake event in our runs. Time your `browse`/`receive` right
   after a fresh wake.
3. **Role matters.** Share sheet *open* → phone acts as sender. Sheet
   *closed* + awake → phone advertises itself as a receiver. The two
   directions need opposite phone states; mixing them up produces exactly
   the "nothing happens" symptom.
4. **"Everyone for 10 Minutes" really expires** — silently reverting to
   Contacts Only, after which the unsigned wake advert no longer wakes the
   phone at all. Re-arm before every session.

## Why this matters for the ecosystem

Open-source AirDrop projects' troubleshooting docs predate this behavior or
assume the phone emits AWDL frames on its own. On iOS 18 at least, a Linux
box that never broadcasts a Continuity advert will conclude — correctly, from
its own instruments — that "the phone is not advertising", and debug its own
radio for hours. If you are building tooling here: **emit the BLE advert
first, and keep it alive.**
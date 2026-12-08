# MT7902 AirDrop research notes

Field notes from getting Apple AirDrop (AWDL) running on a laptop with the
built-in **MediaTek MT7902** (Filogic 310) on Linux — the chip inside many
2023–2026 MediaTek laptops, and the one variant that keeps falling through
the cracks of every open-source AirDrop stack.

Everything here was measured on real hardware, one step at a time, with the
evidence for each claim recorded along the way. Where something did **not**
work, that is documented too — including the exact experiments that ruled
hypotheses out.

## Status at time of writing

| Layer | State |
|---|---|
| mt76 driver: expose P2P-GO on MT7902 | ✅ solved (patch below) |
| Radio TX reaching the air | ✅ proven (fake-MAC probe experiment) |
| RX from the iPhone | ✅ working (thousands of frames) |
| BLE wake of an iOS 18 phone | ✅ working, 0 s to peer |
| AWDL sync with the iPhone | ✅ peer + channel sequence exchanged |
| Service layer (`/Discover`, share-sheet listing) | ❌ unresolved on this chip |

The unresolved layer is reported upstream to
[t4t5/owly](https://github.com/t4t5/owly) (0.5.0). If you own an MT7902
laptop and can run the diagnostics in [docs/](docs/), data is welcome.

## Environment

- Ubuntu 26.10, kernel 7.3.0-11-generic
- MediaTek MT7902 `[14c3:7902]`, driver `mt7921e` / out-of-tree `mt7921e_git`
  (morrownr/mt76)
- iPhone on iOS 18, AirDrop "Everyone for 10 Minutes"
- Dual-band AP, 5 GHz on channel 149
- Stacks tried: seemoo OWL + OpenDrop (via [jedbillyb/airdrop-mt7921](https://github.com/jedbillyb/airdrop-mt7921)) and [t4t5/owly](https://github.com/t4t5/owly) 0.5.0

## The findings, in one paragraph each

1. **[The CNM gate](docs/01-the-cnm-gate.md)** — mt76 only advertises the
   P2P-GO / multi-channel interface combinations when the firmware reports
   `MT792x_FW_CAP_CNM`. MT7902 firmware does not, so the kernel silently
   refuses every P2P-GO bring-up with `EBUSY`. A small patch adds a
   single-channel P2P-GO quota; forcing the full dual-channel table instead
   fails wiphy validation with `-EINVAL`.
2. **[iOS 18 stays asleep until poked over BLE](docs/02-ios18-ble-wake.md)** —
   on iOS 18 the phone emits **zero** AWDL frames on any of 14 channels until
   it hears an Apple Continuity BLE advertisement. After one, it wakes in
   under a second and floods vendor-action frames on channels 6 and 149.
   Every "Linux can't do AirDrop with this phone" report I could find predates
   this behavior or never controlled for it.
3. **[Proving TX left the antenna](docs/03-tx-air-proof.md)** — a reusable
   trick: inject probe requests from a fabricated MAC and wait for someone to
   answer. The router answering proves the radio transmits, cleanly separating
   "frames never leave the chip" from "the phone ignores us".
4. **[Where it stops](docs/04-where-it-stops.md)** — with wake, sync, RX and
   TX all verified, the remaining gap is the mDNS/service layer: the phone
   syncs at the AWDL level but never answers `/Discover` and never lists the
   computer, on this chip only (owly works on MT7925/Intel/Realtek).

## The driver patch

`patches/0001-mt792x-add-single-channel-p2p-go-quota.diff` applies to
morrownr/mt76 (and the in-tree mt76 with minor context drift). It adds one
`P2P-GO` limit to the base interface combination:

```sh
git clone https://github.com/morrownr/mt76 && cd mt76
patch -p1 < 0001-mt792x-add-single-channel-p2p-go-quota.diff
make -j$(nproc) && sudo make install   # then reboot or reload the module
```

Verify with:

```sh
iw phy phy0 info | grep -A3 "interface combinations"
# expect: #{ managed } <= 4, #{ AP } <= 1, #{ P2P-GO } <= 1
```

`patches/0002-*.diff` is optional instrumentation that prints exactly which
step of device registration fails (`-EINVAL` and friends) — useful if you
try more aggressive table changes.

## Repo layout

```
docs/    the four findings, with raw evidence
patches/ driver patches
logs/    sanitized log excerpts (MACs and hostnames replaced)
```

All MAC addresses in logs are sanitized (`02:…` prefixes are fake). License:
GPL-3.0-or-later for the patches (mt76 is GPL), CC-BY-4.0 for the notes.
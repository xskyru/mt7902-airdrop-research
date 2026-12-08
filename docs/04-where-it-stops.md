# 4. Where it stops: the service layer on MT7902

## What is verified working

On Ubuntu 26.10 / kernel 7.3.0 / patched mt76 / owly 0.5.0 / iPhone iOS 18:

| Step | Evidence |
|---|---|
| Radio TX reaches the air | fake-MAC probe experiment, AP answered (doc 03) |
| RX from the phone | `rx_action` climbing into the thousands; `rx_data`/`delivered` in the dozens |
| BLE wake of the phone | Continuity advert → `phone heard: pass` in **0 s** (doc 02) |
| AWDL sync | peer `02:aa:bb:cc:dd:ee` (sanitized) added, full 16-slot channel sequence received |
| Wi-Fi coexistence | shared mode: 199/199 pings to gateway during the session, 0 s gap |

## What does not work

- `owly browse` → `trying AWDL peer …` → returns with **no receivers**: the
  phone never answers the `/Discover` mDNS query.
- The computer never appears in the iPhone's AirDrop share sheet
  (tried: sheet open, sheet closed, phone airplane-mode toggle, re-armed
  Everyone).
- Phone → computer transfer: never starts.

`owly test-card` summary on this hardware:

```
probe: pass | NetworkManager: pass | baseline: pass | start: pass
phone heard: pass
shown on the phone: fail
phone -> computer: fail
stop: pass | Wi-Fi after teardown: pass
```

## Why this is MT7902-specific (probably)

The same owly 0.5.0 release reports both-direction success on MT7925
(`mt7925e`), Intel AX/BE cards, and several Realtek cards — including on
kernels 7.2/7.3. The differences on this machine:

1. The chip is MT7902, a variant absent from owly's tested table
   (`allow_untested = true` was required).
2. The driver is out-of-tree mt76 with a hand-added single-channel P2P-GO
   quota (doc 01), because the firmware lacks the CNM capability bit.
3. Injection in shared mode rides a monitor vif MAC-aliased to the station;
   whether unicast *data* frames (as opposed to action frames and probes)
   are transmitted and ACKed identically on this firmware is unverified —
   the fake-MAC test proved probes leave, not data frames.

Leading suspicion: unicast data frames from the monitor vif do not reach the
phone (or are not ACKed), so the mDNS exchange — which rides data frames —
never completes, while everything riding action frames (wake, presence,
sync) works. That would neatly explain the exact boundary observed.

## What would settle it

- An `owly capture` of a session on this chip, analyzed frame-by-frame
  (maintainers' domain).
- The same test on a genuine MT7921/MT7922 card with the stock driver: if it
  passes there, the boundary is firmware behavior, not protocol.
- Exclusive/active-monitor mode results on this chip (tested here only in
  the older OWL stack, where the same boundary appeared).

## Reproduction checklist

If you have an MT7902 laptop and want to confirm or extend this:

1. Apply `patches/0001` to morrownr/mt76, install, reboot.
2. `sudo apt install ./owly_*.deb`, set `allow_untested = true` in
   `/etc/owly/radio.toml`.
3. Put the AP on channel 6, 44 or 149 (shared mode requirement).
4. Keep a Continuity BLE advert alive (doc 02; a re-register loop).
5. `owly radio up` → `owly test-card` → answer its prompts honestly.
6. Attach the JSON report to the upstream issue.
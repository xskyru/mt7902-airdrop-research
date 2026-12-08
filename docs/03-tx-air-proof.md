# 3. Proving TX left the antenna: the fake-MAC probe experiment

## The question

After AWDL sync succeeds but nothing comes back from the phone, there are
only two possible worlds:

- **A**: our injected frames never leave the chip (driver/firmware TX path
  broken — plausible on out-of-tree mt76 builds)
- **B**: frames leave fine, and the phone simply ignores them (protocol /
  iOS-side issue)

These call for completely different fixes, and on a monitor interface you
cannot see the difference from the outside: your own injected frames echo
back locally, which *looks* like transmission.

## The trick

Inject 802.11 **probe requests from a fabricated source MAC** on the AWDL
channel, and watch for **probe responses addressed to that MAC**:

```sh
# minimal injector (also shipped in mt7921-dual-channel/scripts/inject.py)
python3 inject.py mon1 02:11:22:33:44:55 40
# concurrently:
tcpdump -i mon0 -w proof.pcap 'type mgt'
```

Any AP in range that answers wildcard probes will reply to *our* fake MAC.
Its response, captured on the monitor interface, is proof the probe reached
the air.

## Result on this hardware

```
BSSID:dc:d8:7c:55:7e:c1  DA:02:11:22:33:44:55  Probe Response (SSID)
```

Dozens of probe responses from the local AP addressed to the fabricated MAC.
**World A is ruled out: the radio transmits.** The remaining gap is at the
service layer (world B), which reframed the entire investigation — and is
what the upstream report says.

## Caveats

- Some APs refuse to answer wildcard probes from unknown MACs; if you get no
  responses, try another channel/time or a different AP before concluding TX
  is broken. A *negative* result here is weak evidence; a *positive* one is
  conclusive.
- Run the injection on the interface that owns the channel context (the GO
  vif or the tuned monitor), not on a vif that cannot reach the radio.
- Clean up fabricated-MAC interfaces afterwards (`iw dev monX del`).

This experiment takes two minutes and has saved more debugging time than any
other tool in this project. Steal it.
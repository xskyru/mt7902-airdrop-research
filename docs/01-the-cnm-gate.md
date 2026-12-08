# 1. The CNM gate: why the kernel refuses P2P-GO on MT7902

## Symptom

Everything that brings up a P2P-GO interface (hostapd-based AWDL relays,
`airdrop-mt7921`'s `go-up`, anything borrowing the multi-channel interface
combination) dies with:

```
RTNETLINK answers: Device or resource busy
```

…at `ip link set go0 up`, right after `iw phy phy0 interface add go0 type
__p2pgo` *succeeds*. The interface exists; the kernel just will not let it
run.

## Diagnosis

`iw phy phy0 info` on an unpatched system shows only the base combination:

```
valid interface combinations:
 * #{ managed } <= 4, #{ AP } <= 1,
   total <= 4, #channels <= 1, STA/AP BI must match
```

Compare a genuine MT7921/MT7922, which advertises the chanctx table with
`#{ P2P-GO } <= 1 … #channels <= 2`.

The table is chosen in `mt792x_core.c`:

```c
if (dev->fw_features & MT792x_FW_CAP_CNM) {
        wiphy->iface_combinations = if_comb_chanctx;   /* P2P-GO, 2 channels */
} else {
        wiphy->iface_combinations = if_comb;           /* base, 1 channel   */
}
```

**The MT7902 firmware does not report `MT792x_FW_CAP_CNM`.** The firmware
files are identical to MT7921's (verified byte-for-byte against
linux-firmware), the ASIC revision reads `79020000`, everything loads — the
capability bit is simply absent. This is a firmware/hardware boundary; no
userspace tooling can conjure the combination back.

## The wrong fix (documented so you don't repeat it)

Forcing `cnm = true` in the driver makes the full dual-channel table
advertised — and `ieee80211_register_hw()` then rejects the wiphy:

```
DBG: ieee80211_register_hw failed ret=-22    (-EINVAL)
```

The dual-channel combination requires multi-radio/multi-channel hardware
support that this chip's configuration does not declare. The device fails to
register at all; Wi-Fi disappears.

## The right fix

The GO in the AirDrop relays only ever shares the AP's channel
(`GO channel -> ch149 (following STA wlp4s0 on ch149)`), so dual-channel
capability is not actually needed. Add a **single-channel** P2P-GO quota to
the base table instead — see
`patches/0001-mt792x-add-single-channel-p2p-go-quota.diff`.

Result:

```
 * #{ managed } <= 4, #{ AP } <= 1, #{ P2P-GO } <= 1,
   total <= 5, #channels <= 1, STA/AP BI must match
```

`go-up` then completes: `AP-ENABLED`, and on this driver build even the
active-monitor ACK vif (`mon1`) comes up alongside.

## Debugging notes worth keeping

- If `ieee80211_register_hw` fails silently, the optional
  `patches/0002-*.diff` prints the failing step and errno. Without
  instrumentation the kernel says nothing at all.
- After rebuilding, **fully unload the module stack** before reloading
  (`rmmod mt7921e_git mt7921_common_git mt792x_lib_git mt76_connac_lib_git
  mt76_git`). A partially unloaded stack keeps running the old code and makes
  every subsequent test a lie. This cost an entire debugging cycle here.
- The kernel's own `dmesg` gives no hint for the EBUSY. The information is
  only in the interface-combination table.
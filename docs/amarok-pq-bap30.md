# `amarok-pq-bap30`: the 2H6 app for clusters that know RDK only at BAP 3.0

This recipe needs `FL_2H6907273___0003`. It was tested in a car: a Golf 6 with the cluster `5K0 920 872` SW 0607. It is
[`amarok-pq`](amarok-pq.md) plus 2 bytes in DB_51, and the matching ROM sum.

## Why

The 2H6 app tells the cluster BAP-Config `03 01 07 00 04 03`: BAP 3.1, LSG class 07, DF 4.3. This is in a car log of
the 2H6 on a PQ car (`0x6DD 01 C2 03 01 07 00 04 03`). The older PQ clusters have only BAP 3.0 objects for the RDK.
For example, the Golf 6 `5K0 920 872` SW 0607 and `5K0 920 873 C` SW 0821 have `3.0 / DF 3.0` and `3.0 / DF 4.0`. A
cluster rejects a module whose BAP minor is higher than its own. It never sends GetAll and stores B200100. The DF
major must match, and the DF minor is not checked (see
[BAP_RE versions](https://github.com/MIGINC/BAP_RE/blob/main/docs/protocol/versions.md)).

This recipe makes the 2H6 announce `03 00 07 00 04 00`, the same BAP-Config as the 3AA F.

## What it changes

The BAP stack of the app has one descriptor table per LSG in the fixed page. One record per FCT is followed by the LSG
header: a pointer to the 6 BAP-Config bytes, the LSG ID, a static FunctionList and the record count. The 3AA F has the
same layout, without the records for `0x19` and `0x1A`. The BAP-Config bytes are in the ROM only once, and only the
header points to them.

| Block offset | Address | Old → new | |
|---|---|---|---|
| DB_51 `0xD455` | `0x7F5455` | `01` → `00` | BAP minor: 3.1 → 3.0 |
| DB_51 `0xD459` | `0x7F5459` | `03` → `00` | DF minor: 4.3 → 4.0 |

Also the 3 `amarok-pq` changes in DB_50 (C114CF0 timeout, and the Aktiv bit in both FSG-Setup senders).

## Not changed, and why

- **Static FunctionList `38 07 FF E0` and the record count `0x12`.** The FunctionList that the app sends comes from an
  NvM block, not from this table (see [`temp.md`](temp.md)). Its default is `38 07 D9 00`, and with the temperature
  patch it is `38 07 F9 00`, as in the car log. Neither has `0x19` or `0x1A`. In the car log the module never sent
  `0x19` or `0x1A`. The emulator GetAll of `amarok-pq-temp` was 45 bytes, which is exactly the announced functions.
  Thus the cluster sees only DF 4.0 functions and lengths. Without an emulator run, a change to the record count is
  a risk without a gain.
- **FCT sizes.** FCT `0x02` to `0x18` have the same class, type and size at DF 4.0 and DF 4.3 in the BAP_RE catalogue.
  Only the GetAll maximum differs (48 and 63 bytes), because of `0x19` and `0x1A`, which this app does not announce.

## Checksums

The ROM sum word `0x7C3FFE` is the 16-bit byte sum of DB_50 (without the word) and DB_51. Stock 2H6: `375E`.
`amarok-pq`: `37BF`. This recipe: `37BB`. Block CRC32: DB_50 `B2E67A53`, DB_51 `6AB0B983`.

## Tested in a car

Golf 6, cluster `5K0 920 872` SW 0607 (BAP 3.0 RDK objects only):

- The cluster works with the module and stores no faults.
- **Load selection.** BAP_RE has an untested lead that the WheelSet (`0x17`) load codes 1 and 2 are swapped between
  DF 4.0 and DF 4.3. With this recipe, full load on the cluster raises the rear target pressures, so the 2H6 and the
  DF 4.0 cluster agree on the codes.
- The 2H6 sends FCT `0x0D` (SystemOnOff) also as StatusAck (opcode 5), and the 3AA F does not. This cluster accepts
  it without a fault, so the recipe leaves it as it is.

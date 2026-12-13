# `amarok-pq-bap30-a0loc`: wheel localization from `0xA0` telegrams

This recipe needs `FL_2H6907273___0003`. It is [`amarok-pq-bap30`](amarok-pq-bap30.md) plus 63 bytes in DB_50, and the
matching ROM sum. DB_51 is the same as in `amarok-pq-bap30`.

## Why

With `amarok-pq-bap30` and Autel MX-Sensors (programmed with the Autel "VW Tiguan" profile), the module never learned
the wheel positions. It stored **C1239F0** (positioning not possible), and the cluster showed no pressures.

The module finds the side of the car from the rotation direction in the telegrams. A dump of all received telegrams on
CAN (see "How it was found") shows what the MX-Sensor sends:

| Type (byte 0) | Length | Byte 5 | When |
|---|---|---|---|
| `0x00` | 8 | pressure | while driving, single telegrams |
| `0xA0` | 9 | pressure | while driving, most often, in bursts of 3 |
| `0x88` | 11 | pressure | when the car starts to move, alternating with `0xC1` |
| `0xC1` | 7 | rotation direction | when the car starts to move, alternating with `0x88` |

The direction is in byte 7 of `0xA0`, byte 9 of `0x88` and byte 5 of `0xC1` (bit 7 = valid, bits 3-2 and 1-0:
`01` right, `10` left). The `0x00` telegrams have no direction byte.

The telegram handler `F3:A8F5` sends a telegram to localization only if `F3:BE9C` returns 1. `BE9C` accepts only the
types `0x00` and `0x20`. A type `0x00` telegram gets the direction that was stored for its slot, so with the MX-Sensor
no telegram with a direction ever reached localization. The same check is in the 5Q0 app.

## What it changes

| Block offset | Address | Old → new | |
|---|---|---|---|
| DB_50 `0xE95F` | `0x7CE95F` | `CALL $BE9C,$F3` → `CALL $A100,$F7` | type check in the telegram handler goes to the insert |
| DB_50 `0x1E100` | `0x7DE100` | free (`FF`) → 59 bytes | the insert |
| DB_50 `0xEB39` | `0x7CEB39` | `10` → `08` | reverse check, see below |
| DB_50 `0x3FFE` | `0x7C3FFE` | `37BB` → `1690` | ROM sum |

### The insert (`F7:A100`)

```
A100  PSHB              ; nib
      LDAB 5,S          ; telegram type (the handler's argument)
      CLRA
      PSHD
      LDAB 2,S
      CALL $BE9C,$F3    ; stock check
      LEAS 2,S
      CMPB #1
      BEQ  DONE         ; types 0x00/0x20: stock path, B = 1
      LDAA 5,S
      CMPA #$A0
      BNE  RET0
      LDAA $20BF        ; A0 repeat filter of the handler
      BNE  RET0
      CLRA
      CLRB
      PSHD              ; type 0: only the nib/mask part of BE9C
      LDAB 2,S
      CALL $BE9C,$F3
      LEAS 2,S
      CMPB #1
      BNE  RET0
      CALL $AC81,$F3    ; stock gates of the handler
      CMPB #1
      BNE  RET0
      CALL $AB1B,$F3    ; localization input only
RET0  CLRB              ; the handler skips the rest
DONE  LEAS 1,S
      RTC
```

A `0xA0` telegram goes only into localization (`AB1B`: ID, direction, RSSI). The sensor table, the slot store and the
pressure processing still see only `0x00` and `0x20`, as in the stock app.

### Reverse check

`AB1B` treats the direction as neutral while the state bit `0x0010` (word `0x2733`) is set. The stock app sets that bit
when the car passes 10 km/h with the reverse light on (`F2:A690`), and the bit stays until the next start. The recipe
tests `0x0008` instead (`0xEB39` `10` → `08`), which is set only while the reverse light is on (`0x390` Gate_Komf_1,
byte 4 bit 4). This was not the cause of C1239F0. It only prevents a lost learning drive after reversing faster than
10 km/h.

## Wheel faults stored by other builds

The module stores a fault bit per wheel in NvM block 9 (RAM `0x1772`, bit `0x10 << slot`). `F3:B1F0` sets it after 5
telegrams in a row with certain invalid values, for example pressure byte 0 or temperature byte 0. While the bit is set, the handler does not store the
pressure of that wheel. The cluster then shows 25.5 bar (`0xFF`) and the RDK lamp blinks (`0x343` RKS_RDK_Blinkbit).
VCDS shows no fault. The app clears the bit only in a few cases (for example when a new sensor is learned in that
slot). In the test car it did not clear by itself.

In the test car, diagnostic builds that showed other values in the temperature field had set this bit for all four
wheels. A one-time build cleared it. A module that never ran such a build does not have the bit set.

## Checksums

ROM sum: `1690`. Block CRC32: DB_50 `EC8DF01A`, DB_51 `6AB0B983`.

## How it was found

Diagnostic builds of this recipe sent each telegram that the byte decoder assembled (`F5:9F66`, buffer `0x2475`) on
CAN `0x6D7`/`0x6D8`, and the handler state after each telegram. They used free flash at DB_50 `0x1E100` and the CAN
messages 4 (`0x6D7`, BAP_Debug_Data) and 2 of the module. These builds are not in this repo.

## Tested in a car

Golf 6, cluster `5K0 920 872` SW 0607, four Autel MX-Sensors:

- All four positions learned and stored (left/right from `0xA0`, axle from RSSI: the module is at the rear right).
- Pressures on the cluster (BAP FCT `0x11`), no lamp, no faults.
- The insert ran byte for byte in the diagnostic builds. This exact file was not flashed yet.

Not tested with genuine `5Q0 907 275 B` sensors.

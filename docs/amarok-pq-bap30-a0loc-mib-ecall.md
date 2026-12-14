# `amarok-pq-bap30-a0loc-mib-ecall`: tyre pressures on the MIB STD2 PQ head unit

> **Needs two more changes outside this repository:** a gateway (J533) route for `0x6B7` and `0x66A`, and an HMI
> insert on the head unit that shows the data in the stock RDK screens. The module alone does not show anything
> on the head unit.

Tested in a Golf 6 (cluster 5K0920872 SW 0607, Autel MX-Sensor, MIB STD2 PQ P0480T):
- the cluster works as with `amarok-pq-bap30-a0loc`;
- the head unit shows the four pressures and the target pressures;
- the load (full or partial) and the tyre type (the module's profile list, e.g. "Summer 16" / "Winter 16") can be
  selected on the head unit, and the cluster follows.

## Why LSG 0x33

The carcom processor (M30) of the PQ head unit has no BAP client for RDK (LSG `0x07`). It does have one for eCall
(LSG `0x33`), which the PQ cars do not use, and it passes its data to the HMI Java code. So the module speaks to the
head unit as LSG `0x33`: the cluster still gets LSG `0x07` as before, and the HMI insert turns the LSG `0x33`
values back into the stock RDK screens.

## What is added to `amarok-pq-bap30-a0loc`

1. **Second BAP client.** Row 17 of the receive table is `0x6B7` (head-unit requests). The handler gives `0x6B7`
   frames their own handle. 17 function rows have a second list of bindings.
2. **Receive (`F7:A140`).** A head-unit frame for LSG `0x33` is rewritten to LSG `0x07` with the function map below,
   then the stock BAP library handles it.
   - A Get of eCall `0x16`, or the method eCall `0x12`, becomes the array Get of RDK `0x14` `[04 01 05]`. This is
     how the cluster asks for the list. The M30 answers a Get of a cached property itself, but a method always goes
     on the bus.
   - A GetAll (eCall `0x01`) is answered by the mirror itself (item 4).
3. **Transmit mirror.** On the confirmation of message 3 (`0x6DD`, to the cluster), the frame is taken from the
   MSCAN transmit buffer, its header is rewritten to LSG `0x33`, and the copy is sent as message 4 on **`0x66A`**.
   The M30 takes LSG `0x33` answers only on `0x66A`; its per-function receive table is at `0x8053BF5C` in P0480T.
   - BAP-Config is sent as `03 01 33 00 03 05`, the version the M30 expects for LSG `0x33`. FunctionList is sent
     as `38 05 26 78`, which lists `02 03 04 0D 0F 12 15 16 19 1A 1B 1C`.
   - Segmentation state is kept per channel. The module sends segmented messages on channels 0, 1 and 2 at once. A
     continuation is copied only if the start frame of its own channel was copied.
   - Empty TireSizeList pages (count 0, the end of the list) are not copied. Otherwise the M30 caches the empty page
     instead of the list.
4. **StatusAll.** This is the answer to GetAll: 43 bytes on segmentation channel 3, sent with message 2 on
   `0x66A`. Each next frame is sent from the confirmation of message 2.
   - The values come from an image in free RAM at `$2D80`. The `.bss` ends at `$2B2A` and the stack starts at
     `$4000`. The mirror updates the image from every single-frame status.
   - The format follows the BAP rules: properties in FCT order, and byte sequences with a 2-byte length.
5. **Load and tyre type.** The WheelSet result `0x17` `[profile][load]` is sent twice:
   - as the result of the eCall method `0x19`;
   - as the eCall property `0x15` `[profile][load][00][00]`.
6. ROM sum `1690` → `12CE`. Code: 879 bytes at DB_50 `0x1E140`. Message 2 and message 3 confirmations are at
   DB_51 `0xCBA0` and `0xCBA4`.

| RDK (cluster) | eCall (head unit) | |
|---|---|---|
| `02`, `03`, `04`, `0D`, `0F` | the same | `02` and `03` are canned |
| `10` TPMS_Status | `1A` | |
| `11` TirePressure | `1B` | |
| `13` TargetPressure | `1C` | |
| `14` TireSizeList | `16` | Get `16` or method `12` → Get `14 [04 01 05]` |
| `17` WheelSet | `19` (method) and `15` (property) | head-unit method `19` → `17` |
| GetAll | — | answered from the RAM image |

## Gateway

The stock J533 does not route `0x6B7` or `0x66A`. The gateway needs these routes:

```
ICAN:6B7=KCAN+ECAN
ECAN:66A=ICAN
KCAN:66A=ICAN
```

## Head unit

The M30 must have eCall enabled in coding (long coding of 5F). `eCall_0x33_msg_bus` must be set to "CAN-Infotainment"
or "Terminal 15", not Extended.

The HMI insert (RDK bridge) is a jar loaded before the HMI classes. It does four things:
- registers itself as the LSG 51 (`0x33`) control unit and keeps the stock eCall unit off it;
- maps `1A`/`1B`/`1C` to the RDK tyre display;
- maps `15`/`16` to the load and tyre type settings;
- sends a load or tyre type chosen on the screen back to the module as method `0x19` `[profile][load]`.

In the HMI, load level 1 is full load and level 2 is partial (`0x11` / `0x12` in the module). The tyre type is
shown in the car setup menu "Tyres", not on the pressure screen.

## Undo

Flash your original ODX back, or the `amarok-pq-bap30-a0loc` result.

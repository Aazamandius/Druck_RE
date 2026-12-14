# Druck_RE

Tested firmware patches for the VW Group tyre pressure module (RDK, part number `907 273`). A small tool applies
them to **your own** ODX flash file and checks each step. The patches do these things:

- They let a PQ car use the MQB sensor, which is cheaper and easier to get.
- They make the T5 keep its tyre pressures when you switch the ignition off.
- They bring back the cluster's "Aktiv" row, the checkbox that switches the TPMS on and off.
- They make the module announce the tyre temperatures that it already measures.

The companion repo **[BAP_RE](https://github.com/MIGINC/BAP_RE)** describes the BAP side: how the module talks to the
cluster and the radio.

This repo contains no VW files. You supply the ODX. The tool refuses a file that is not the exact original that the
patch was tested on.

## Terms

- **RDK**: Reifendruckkontrolle, the tyre pressure module. Its part numbers end in `907 273`.
- **Sensor**: the wheel sensor. Its part numbers end in `907 275`.
- **3AA F, 3AA H, 2H6, 5Q0**: short names for the module builds 3AA 907 273 F and H, 2H6 907 273 and 5Q0 907 273.
- **App**: the application firmware in the module. The bootloader is not changed.
- **PQ, MQB**: the two VW Group platforms. PQ25 is the T5, PQ35 and PQ46 are, for example, the Golf 5 and the Passat B6.
- **TPMS**: tyre pressure monitoring system.
- **BAP**: the protocol between the module and the cluster. LSG `0x07` is the tyre pressure function group, and an FCT
  is one function in it.
- **Kl 15**: terminal 15, the ignition-on signal.
- **ODX**: the VW flash file for one part number and software version.
- **IPS**: a simple, standard format for binary patches.
- **ROM sum**: a checksum word in the app. The app compares it with its own flash. Each recipe changes this word too.
- **Emulator**: a software model of the module's microcontroller that runs the real firmware with simulated CAN and
  radio input.

## Why

- **Sensors.** PQ cars with direct TPMS, for example the Passat, use **3AA 907 275 F** sensors. These sensors are
  difficult to find, and VW sells them for approximately **€109 each**. The MQB sensor **5Q0 907 275 B** is easy to
  find and costs much less, but the PQ module's app cannot decode it. The **2H6 907 273** app (Amarok) runs on the same
  module hardware, decodes the MQB sensors and uses PQ BAP. On a PQ car it sets **C114CF0**, because only the Amarok
  cluster answers one of its messages. The `amarok-pq` recipe removes that fault.
- **T5 (PQ25).** VW did not release the T5 with direct TPMS. With a 3AA F module fitted, the T5 shows pressures, but
  it forgets them at each start. The 3AA F saves the pressures when Kl 15 goes off. It reads Kl 15 from `ZAS_1`
  `0x572`, and the T5 bus does not have `0x572`. The `t5-kl15-aktiv` recipe reads Kl 15 from `0x570`, as the Amarok
  app does.
- **The Aktiv row.** A PQ cluster shows the "Aktiv" checkbox on the tyre pressure page only when the module asks for
  it. The 3AA F and H never ask. Without the row, you cannot switch the system off or store the pressures from the
  menu. A change of 2 bits brings the row back.

## Sensor types and RF

The two sensors send at 433.92 MHz, and all the module builds use the same receiver hardware. The difference is in
the radio protocol, so the app decides which sensor a module can read. The 3AA app decodes only the 3AA sensor. The
5Q0 and 2H6 apps decode the 5Q0 sensor and some related newer types, but not the 3AA sensor.

| | 3AA 907 275 F (older, PQ) | 5Q0 907 275 B (MQB, also in the Amarok) |
|---|---|---|
| Line code | Differential Manchester | Manchester |
| Bit time | Approximately 52 µs. The decoder measures it from the preamble. | Approximately 52 µs, fixed windows |
| Sync | rtl_433 `0xCCCD` | rtl_433 `0xAA59` |
| Frame | 11 bytes: `ID ID ID ID PP TT F1 F2 F3 CRC CRC` | Byte 0 gives the type. Type `0x88` is 11 bytes: `88 ID ID ID ID PP TT F1 F2 F3 CRC` |
| Check | CRC-16 (poly `0x1021`, init `0`) | CRC-8 (poly `0x2F`, init `0xAA`) |
| Pressure | Absolute, 25 mbar for each step. Gauge = (PP − 40) × 25 mbar | Gauge, 25 mbar for each step |
| Temperature | °C = TT − 40 | °C = TT − 52 |
| Rotation direction | `F3` bits 5 and 4 | `F3` bits 3 and 2, valid when bit 7 is set |
| rtl_433 decoder | [`tpms_bmw_g3.c`](https://github.com/merbanan/rtl_433/blob/master/src/devices/tpms_bmw_g3.c) (BMW Gen2 and Gen3) | [`tpms_bmw.c`](https://github.com/merbanan/rtl_433/blob/master/src/devices/tpms_bmw.c) (BMW Gen4 and Gen5, Audi; protocol 252) |

The field names and the sync words come from [rtl_433](https://github.com/merbanan/rtl_433). We used it as a
reference when we read the decoders in the firmware, and its two decoders above match the firmware's frames. One difference is
still open. rtl_433's Gen3 decoder uses 104 µs bits, but the 3AA app decodes 52 µs bits in the emulator and rejects
104 µs bits. An SDR capture of a real 3AA sensor will show which value is correct.

Both apps find the wheel positions in the same way. The rotation direction gives the side of the car, and the signal
strength gives the axle. They do this only while the car moves.

## Recipes

| Recipe | For | ODX it needs | Tested |
|---|---|---|---|
| `t5-kl15-aktiv` | 3AA F in a T5 (PQ25): pressures saved at Kl 15 off, and the Aktiv row | `FL_3AA907273___0011` | In a T5 |
| `aktiv-3aa-h` | 3AA H on PQ: the Aktiv row | `FL_3AA907273___0012` | In a car |
| `amarok-pq` | 2H6 app on a PQ car with 5Q0 907 275 B sensors: no C114CF0, and the Aktiv row | `FL_2H6907273___0003` | In a car |
| `amarok-pq-bap30` | `amarok-pq` that tells the cluster BAP 3.0 / DF 4.0, for older PQ clusters with only a 3.0 RDK object (see [`docs/amarok-pq-bap30.md`](docs/amarok-pq-bap30.md)) | `FL_2H6907273___0003` | In a car (Golf 6, cluster SW 0607) |
| `amarok-pq-bap30-a0loc` | `amarok-pq-bap30` that also learns the wheel positions from `0xA0` telegrams, for sensors that send the rotation direction only there (Autel MX-Sensor); fixes C1239F0 (see [`docs/amarok-pq-bap30-a0loc.md`](docs/amarok-pq-bap30-a0loc.md)) | `FL_2H6907273___0003` | In a car (Golf 6, cluster SW 0607, Autel MX-Sensor), in diagnostic builds with the same insert |
| `amarok-pq-bap30-a0loc-mib-ecall` | `amarok-pq-bap30-a0loc` plus the MIB STD2 PQ head unit as BAP LSG `0x33` (eCall): pressures, load and tyre type on the head unit; needs a gateway route and an HMI insert (see [`docs/amarok-pq-bap30-a0loc-mib-ecall.md`](docs/amarok-pq-bap30-a0loc-mib-ecall.md)) | `FL_2H6907273___0003` | In a car (Golf 6, cluster SW 0607, MIB STD2 PQ P0480T) |
| `t5-kl15-aktiv-temp` | `t5-kl15-aktiv` and tyre temperatures | `FL_3AA907273___0011` | Base in a T5, temperatures in the emulator |
| `aktiv-3aa-h-temp` | `aktiv-3aa-h` and tyre temperatures | `FL_3AA907273___0012` | Base in a car, temperatures in the emulator |
| `amarok-pq-temp` | `amarok-pq` and tyre temperatures | `FL_2H6907273___0003` | Base in a car, temperatures in the emulator |
| `5q0-temp` | 5Q0 app on MQB: tyre temperatures for the MQB cluster | `FL_5Q0907273___0011` | **Not tested** (static check only) |
| `amarok-pq-temp-mib2` | `amarok-pq-temp` and an MIB2 head unit as a second BAP client, for an upcoming mod | `FL_2H6907273___0003` | **Not tested** (emulator only) |
| `t5-kl15-aktiv-temp-mib2` | `t5-kl15-aktiv-temp` and an MIB2 head unit as a second BAP client, for an upcoming mod | `FL_3AA907273___0011` | **Not tested** (emulator only) |

The "ODX it needs" column gives the file name. `list` and `check` show the flash ID inside the file, for example
`FL_3AA9072730011`.

The `-temp` recipes make the module announce the tyre temperatures (BAP FCT `0x12`). No stock PQ cluster shows them.
On a PQ car you need a cluster or a head unit that reads them. See [`docs/temp.md`](docs/temp.md).

The `-mib2` recipes are for an upcoming MIB2 head-unit mod and are **not tested**. They also need a gateway route.
Do not flash them without that mod. See [`docs/mib2.md`](docs/mib2.md).

Before you flash an ODX onto a module with a different part number, read [`docs/compatibility.md`](docs/compatibility.md).
It gives the three module families, the ident check of each ODX, and which clusters accept the 3AA F and H.

Each recipe changes a small number of bytes and adjusts the ROM sum, so the module's self-test still passes.
The [`docs/`](docs/) folder gives the details and each changed byte.

## Usage

The tool needs Python 3.8 or newer. You do not need to install other packages.

```
python odx_patcher.py list
python odx_patcher.py check FL_3AA907273___0011.odx
python odx_patcher.py apply FL_3AA907273___0011.odx t5-kl15-aktiv
```

`apply` writes `FL_3AA907273___0011_T5_KL15_AKTIV.odx` in the folder of the input file. Use `-o <file>` to write it to
a different file. The tool does these steps:

1. It reads the flash ID from the ODX. If the file is for a different part or version, it stops.
2. It calculates a SHA-256 hash of each firmware block. If a block is not the original, it stops. The hash covers
   only the data, so line endings and the text format have no effect.
3. It applies the recipe's IPS patch to each block.
4. It compares the result with the output hash of the tested file.
5. It writes the new ODX. Only the data and the CRC32 of the patched blocks change.

> **CAUTION:** KEEP YOUR ORIGINAL ODX. IF YOU FLASH IT AGAIN, THE MODULE GOES BACK TO THE ORIGINAL FIRMWARE.

Flash the new file as you flash a usual ODX for that module.

The `.ips` files are standard IPS files. You can apply them to the extracted block data with any IPS tool. If you do
this, you must correct the block CRC32 in the ODX yourself.

## Not supported

- `.frf` containers, and compressed or encrypted blocks. The tool shows a message and stops.
- Other builds: the 3AA F without the Kl 15 change, the 3AA A to E, and the Aktiv row on the 5Q0 MQB app.
- Cross-flashing between module families (old Beru, new Beru, Huf). See [`docs/compatibility.md`](docs/compatibility.md).

## Disclaimer

> **WARNING:** THE TPMS IS A SAFETY SYSTEM. A DEFECTIVE PATCH CAN STOP THE TYRE PRESSURE WARNING. MAKE SURE THAT THE
> WARNING OPERATES CORRECTLY AFTER YOU FLASH THE MODULE.

These patches are research. There is no warranty, and you flash at your own risk. Make sure that the result is legal
in your country. This project has no connection with Volkswagen AG.

## License

MIT, see [LICENSE](LICENSE). Contributions, logs and corrections are welcome. Open an issue.

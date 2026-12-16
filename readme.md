```
Open Source is Intrinsic to Bitcoin
```
# bitaxeNini V1.3

bitaxeNini is a single-ASIC, open source Bitcoin miner built around the **KF1950** ASIC from Whatsminer hashboards. It is derived from the [bitaxeGamma](https://github.com/bitaxeorg/bitaxeGamma): the ESP32-S3 controller, TPS546 core regulator and fan control are carried over, and the ASIC section is redesigned for the KF1950.

It is a Bitshoka project. The aim is a Made in Africa Bitcoin miner that gets people interested in and familiar with Bitcoin mining. Huge thanks to Skot and the Bitaxe community, whose work this builds on.

![bitaxeNini V1.3](doc/bitaxeNini_V1.3_iso.png)

| Top | Bottom |
|---|---|
| ![Top](doc/bitaxeNini_V1.3_top.png) | ![Bottom](doc/bitaxeNini_V1.3_bottom.png) |

## At a glance

| | |
|---|---|
| ASIC | 1 × KF1950 (bottom side) |
| Core voltage | ~0.3–0.4 V, set by firmware over PMBus |
| Core regulator | TPS546D24A, single phase |
| Input | **5 V DC only**, 5.5 × 2.1 mm centre-positive barrel jack |
| Controller | ESP32-S3-WROOM-1, Wi-Fi |
| Fan / temperature | EMC2101, 4-pin 5 V PWM fan, remote diode beside the ASIC |
| PCB | 4 layers, 1.6 mm |

## What's new in V1.3

- **KF1950 footprint corrected.** On V1.2 the core VDD and VSS pads were swapped. V1.3 uses the corrected footprint, and the ASIC area is re-routed.
- **Fan controller power fixed.** The EMC2101 now has its 3V3 supply.
- **VDD monitor:** the op-amp gain is now 3, so it reads up to about 0.6 V without clipping. A 100 Ω resistor isolates its output, and the unused half of the op-amp is tied off.
- **Board cleanup:**
  - vias limited to 0.3 and 0.4 mm drills
  - metric track widths and 0.16 mm minimum clearance
  - the large front copper window and the copper logo removed, so no signal copper is left exposed
  - silkscreen cleaned up
- **Test points:** now named on the silkscreen. Names ending `_IN` are on the ESP32 side of the ASIC, and `_OUT` on the chain side.

## Status

V1.2 was built and works apart from the reversed core connection, which V1.3 fixes. V1.3 has not been built yet.

This is an _advanced_ build. Check [assembly.md](assembly.md) for hand-assembly tips.

## PCB hardware

This repo contains the full [KiCad](https://www.kicad.org) 10 design.

- **Ordering:** the gerbers and drill files are in `Manufacturing Files/gerbers`.
  - Minimum features are 0.16 mm track/space and 0.3 mm drill.
  - Order **ENIG** finish. The ASIC's exposed copper needs a flat surface for the heatsink pad.
  - Order stencils for both sides, from the top and bottom paste layers.
- **JLCPCB order:** everything is in `Manufacturing Files/JLCPCB`.
  - `BitshokaNini_V1.3_Gerbers_JLCPCB.zip`: gerbers and drill files.
  - `BitshokaNini_V1.3_BOM_JLCPCB.xls`: BOM with an LCSC part number on every line. A `.csv` copy is included.
  - `BitshokaNini_V1.3_CPL_JLCPCB.csv`: placement file for the same parts.
  - Assembly is two-sided. Check part rotations in JLC's placement preview.
- **Other assemblers:** `Manufacturing Files/BitshokaNini_V1.3.csv` is the general BOM and `BitshokaNini_V1.3-all-pos.csv` the full placement file.

### Hand-placed parts

These parts are left off the JLCPCB BOM. Buy them separately and solder them by hand after assembly:

| Part | Designators | Source |
|---|---|---|
| Panasonic EEF-GX0D561R, 560 µF 2 V SP-Cap | C18, C19, C20, C36, C72 | DigiKey **PCE5057CT-ND** |
| Eaton FP0805R1-R07-R, 72 nH inductor | L1 | DigiKey **283-FP0805R1-R07-RCT-ND** |
| 0.91" 128 × 32 SSD1306 I2C OLED module, 4-pin | J3 | AliExpress |
| 4-pin 2.54 mm fan header, Molex 0470531000 or equivalent | J6 (bottom) | Any source |
| KF1950 ASIC | U8 (bottom) | Salvaged from Whatsminer hashboards; not sold on its own |

## Cooling

The KF1950 has no exposed die, so most of its heat goes into the PCB through the vias under the chip.

- **Bottom heatsink:** sits directly on the ASIC. The silkscreen shows a 40 × 40 mm outline between mounting holes H5–H8.
- **Top heatsink:** optional, sized 10 × 10 mm or smaller. It goes over the copper area above the ASIC, which exposes both the core VDD and GND.
  - **Use an insulating thermal pad.** Bare metal or conductive paste there shorts the core rail.
- **Fan:** a 4-pin 5 V PWM fan on J6 is required.

## Power supply

- **5 V DC only.** Anything higher damages the board, and there is no reverse-polarity or over-voltage protection.
- Budget about 25 W, and use a supply rated 30 W (6 A) or more that holds 5 V under load.
- The barrel jack is rated for 5.5 A.

## Connectors and programming

- **USB-C (J5):** data only. VBUS is not connected, so the board must also be powered from the barrel jack while flashing.
- **Tag-Connect TC2030 (J2):** alternative programming and serial access.
- **J3:** 0.91" SSD1306 I2C OLED display (hand placed, see above).
- **J4 (BAP):** accessory port (not fitted by default).
- **SW1 / SW2:** RESET and BOOT.

## Firmware

KF1950 support is in the `nini-kf1950` branch of [kuenrg153/ESP-Miner](https://github.com/kuenrg153/ESP-Miner/tree/nini-kf1950), a fork of [ESP-Miner](https://github.com/bitaxeorg/ESP-Miner).

Stock Bitaxe firmware has no KF1950 support, and its default core voltages are far above what the KF1950 takes, so **do not flash stock Bitaxe firmware on this board.**

## More information

- [building.md](building.md): PCB ordering tips
- [assembly.md](assembly.md): assembly tips
- [Bitaxe](https://bitaxe.org) and the [Open Source Miners United](https://discord.gg/osmu) Discord

## License

GPL-3.0; see [LICENSE](LICENSE).

# Apotekare 4U

![Panel](images/panel.png)

A four-band shelving and peak filter for Loudest Warning 4U (banana jacks), with voltage control of every band and separate HP, BP and LP outputs from the two middle bands.

**Not built or tested yet.** The board passes KiCad's design checks, but nobody has assembled one. The board layout is not included here.

## Interactive bill of materials

Download [`bom/ibom.html`](bom/ibom.html) and open it in a browser. Click a part to see where it goes, and tick parts off as you place them. The "Fitted" column shows which parts are meant for JLCPCB assembly and which are soldered by hand.

The "Mouser" column links to a Mouser search for each part. Where the JLCPCB part is a brand Mouser may not carry, the link is for an equivalent with the same value and package. Check stock and size before you order.

## Files

| What | Where |
|---|---|
| Schematic | [`schematic.pdf`](schematic.pdf), or `shelves_v60.kicad_sch` in KiCad 10 |
| Panel | `Shelves Panel/` |

## Building

- JLCPCB doesn't stock the SSI2164 / V2164M chips (SOIC-16). Solder IC5, IC8 and IC11 yourself.
- You also solder the banana jacks (Cinch 108-0901-001 or 108-0903-001), pots, LED and power header.
- Power is a 4-pin Molex KK header: 1 = +12 V, 2 and 3 = ground, 4 = -12 V. Check your cable, because some 4U systems use the opposite order.

## Credits and license

Based on the Shelves hardware design by Émilie Gillet, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), from the [eurorack repository](https://github.com/pichenettes/eurorack). This is an independent adaptation, not made or endorsed by the original designer.

Changes: converted to KiCad and the 4U format, with banana jacks, attenuverters on the CV inputs, a new board layout, a new panel and some different parts.

This version is by Metaheuristic Labs, under the same [CC BY-SA 3.0](LICENSE) license.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-light.png">
  <img src="docs/images/logo-dark.png" alt="Schenktronics" width="320">
</picture>

# ST-03 Attenuverter

A 6HP Eurorack quad attenuverter from **Schenktronics**. Each of its four channels attenuates or inverts a signal, anywhere from full level, through zero, to full level inverted. Every input is normalled to +5 V, so with nothing plugged in, each channel is a manual offset from -5 V to +5 V.

<img src="docs/images/outline-front.svg" alt="Attenuverter front panel" width="160">

## Features

- 6HP, 20 mm deep. 16 mA on +12 V and 9 mA on -12 V.
- Four channels, each turning a signal down, off, or inverting it
- Knobs with a printed zero mark at the top of their travel
- Inputs normalled to +5 V: four manual offset voltages when nothing's plugged in
- A resettable fuse on each power rail
- Kits come with the surface-mount parts already soldered and tested: 54 through-hole joints to build

## Documentation

| Document | For | PDF |
|----------|-----|-----|
| [User Manual](docs/manual.md) | Using the module | [PDF](docs/pdf/ST-03_Attenuverter_User_Manual.pdf) |
| [Assembly Guide](docs/assembly-guide.md) | Building the kit | [PDF](docs/pdf/ST-03_Attenuverter_Assembly_Guide.pdf) |
| [Bill of Materials](docs/BOM.md) ([CSV](docs/BOM.csv)) | Parts and sourcing | |

## Repository layout

```
hardware/
  ST-03_Attenuverter.step          3D model of the assembled module
  attenuverter/                    Main PCB (KiCad 10)
    Attenuverter.kicad_sch           Schematic
    Attenuverter.kicad_pcb           PCB layout
    Attenuverter.step                3D model
    attenuverter BOM.xlsx            Original BOM spreadsheet
  panel/                           Faceplate (KiCad 10, made as an aluminum PCB)
    AttenuverterFaceplate.kicad_pcb  Faceplate layout
    AttenuverterFaceplate.step       3D model
  jig/                             3D-printable solder jig (see below)
    ST-03_Solder_Jig.stl             Holds the pots and jacks while you solder
docs/                              Manual, assembly guide, BOM, images
  pdf/                               PDF versions of the manual and assembly guide
```

The `.github/` folder holds the automation that builds the PDFs. You can ignore it.

## Fabrication

| Board | Size | Layers | Thickness | Notes |
|-------|------|--------|-----------|-------|
| Main PCB | 30 x 100 mm | 2 | 1.6 mm | Standard green is fine. Surface-mount parts on the back. |
| Faceplate | 30 x 128.5 mm | 1 | 1.6 mm | Aluminum PCB, white solder mask, black silkscreen. Only the front copper layer is used, so FR4 works too. |

## Sourcing your own parts

The [BOM](docs/BOM.md) lists every part, including the surface-mount ones the kits ship with already soldered. The jack pads are oval so the board can also take panel-mount style jacks, which may be easier to source. The CUI MJ-3507 is one example: its sleeve is a solder lug rather than a pin, so each one needs a short wire from that lug to the jack's square pad.

## Solder jig (optional)

[`hardware/jig/ST-03_Solder_Jig.stl`](hardware/jig/ST-03_Solder_Jig.stl) is a 3D-printable jig (41 x 115 x 17.5 mm) that holds the four pots and eight jacks square and centered while you solder them. It replaces the faceplate as the alignment guide, so you fit the faceplate after soldering.

1. Print it in PLA, pockets facing up. It needs no supports.
2. Fit the power header and check for shorts first, as in Steps 1 and 2 of the [Assembly Guide](docs/assembly-guide.md).
3. Take the nuts off the jacks.
4. Fit the pots and jacks into the front of the PCB, the side with the part outlines. Don't solder them yet.
5. Lower the jig over the parts, pockets down, with the end engraved "J1" over J1. Wiggle it until every pot and jack seats in its pocket, with the pot shafts in the round holes. The pocket mouths are chamfered to guide the parts in.
6. Turn the whole stack over so the jig sits on the bench and the back of the PCB (printed "ST-03 v1.1") faces up. Solder all the joints. The board sits 4 mm above the jig, so the plastic stays well clear of the iron.
7. Lift the board out of the jig and continue from the faceplate step of the Assembly Guide.

The pockets are a close fit (0.1 mm per side). If your printer makes holes small and the jack threads or pot shafts won't drop in, try a slightly larger horizontal-expansion or hole-compensation setting in your slicer.

## License

This hardware design and its documentation are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [LICENSE](LICENSE).

The Schenktronics name and logo are trademarks of Schenktronics LLC and are not covered by the CC BY-NC-SA 4.0 license.

## Links

- Shop: <https://schenktronics.com/product/st-03/>
- Docs page: <https://schenktronics.com/docs/st-03/>
- Website: <https://schenktronics.com>

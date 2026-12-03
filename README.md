![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg)

# Standard Cells Regulated Pump

A fully digital regulated charge pump for SKY130, built only from standard cells and implemented as a custom analog layout for Tiny Tapeout. A ping-pong voltage doubler is driven by a non-overlapping clock stage whose tristate outputs are controlled by an inverter-based amplifier, so the output is regulated from a 0.8 V supply to about 1.3 V.

## General Description

This repository contains the design files for a regulated voltage pump made entirely of `sky130_fd_sc_hd` standard cells. A ping-pong voltage doubler boosts the supply, and a regulation loop built from an inverter amplifier decides how much drive the pump receives. The amplifier compares a reference point (VIM), taken from an external voltage divider, against AGND, and its output controls the tristate inverters (`sky130_fd_sc_hd__einvn_8`) at the output of the non-overlapping clock (NOC) stage. Several inverters are wired in parallel so the drivers can supply enough current to the output.

The inverter block does not run from the 1.8 V digital supply. Its supply rail is brought out on `ua[4]` (Vin) and its ground on `ua[5]` (GND), and Vin must be between 0.8 V and 1 V.

## Academic Motivation

The design combines ideas from two IEEE TCAS-II briefs:

- Z. Gu et al., "Design of All-Digital Two Phase Ping-Pong Switched Capacitor Voltage Doubler Power Converter," IEEE TCAS-II, vol. 70, no. 10, Oct. 2023. It presents a voltage doubler built from inverter logic that blocks reversion losses with extra switches, was fabricated in 55 nm, and works with digital design flow cells.
- S. Lee et al., "A PSRR-Enhanced Fast-Response Inverter-Based LDO for Mobile Devices," IEEE TCAS-II, vol. 71, no. 6, Jun. 2024. It uses CMOS inverters as the error amplifier of a regulator and was implemented in 28 nm.

This project adapts both ideas to the open SKY130 bulk CMOS process. The pump comes from the first paper and the inverter-based amplifier as the regulation element comes from the second, with everything built from standard cells.

## Project Objectives

- Build a regulated charge pump that is fully digital in the sense that it uses only SKY130 standard cells.
- Fit the design in the smallest analog Tiny Tapeout area (1x2 tiles).
- Reach an output of about 1.3 V from a 0.8 V supply.
- Export GDS and LEF files compatible with the Tiny Tapeout analog flow.

## Project Summary

| Item | Value |
|---|---|
| Top module | `tt_um_regulated_pump` |
| Process | SKY130 |
| Target | Tiny Tapeout analog/custom layout |
| Tile size | 1x2 (the minimum for analog projects) |
| Design type | Regulated charge pump / ping-pong voltage doubler |
| Cells used | `sky130_fd_sc_hd__inv_16` (amplifier), `sky130_fd_sc_hd__einvn_8` (tristate drivers) |
| Analog pins | 6: `ua[0]` Out, `ua[1]` VIM, `ua[2]` AGND, `ua[3]` CAP, `ua[4]` Vin, `ua[5]` GND |
| Supply | 0.8 V to 1 V on Vin |
| Output voltage | about 1.3 V from a 0.8 V supply |
| Clock | 2.56 MHz from the Tiny Tapeout board clock |
| Project Supervisor | Jose Luis Valtierra Sanchez de la Vega |
| Project Participants | Isaac Cadena, Sergio Ramirez, Luis Jauregui, Iram Nunez, Adrian Tapia, Marlon Reyes, Sarahi Alvarez, Dylan Gutierrez, Karlos Hernandez, Carlos Montoya, Casandra Anaya, Gerardo Lopez |

## Design Concept

A traditional all-digital voltage doubler uses two cross-coupled inverters and two capacitors. It loses charge to reversion currents whenever the two clock phases overlap or leave a dead time between them. The ping-pong topology avoids this with extra transistors in the loss path, and it only needs well-behaved non-overlapping clock phases, which a NOC stage provides.

In this project the NOC stage ends in tristate inverters, and those are what the regulation loop acts on. The amplifier is made of `inv_16` inverters. It compares the reference point VIM, set by an external voltage divider, against AGND, and its output drives the tristates, so the pump is driven more or less depending on where the output stands against the reference. Because the amplifier is made of inverters, it works at the low supply voltage of 0.8 V to 1 V, where a conventional differential amplifier would run out of headroom.

An optional small capacitor (picofarads) can be connected from CAP (`ua[3]`) to AGND (`ua[2]`) if the loop needs it.

## Pinout

| Pin | Name | Direction | Function |
|---|---|---|---|
| `ua[0]` | Out | output | Regulated output |
| `ua[1]` | VIM | input | Reference point from a voltage divider, compared against AGND |
| `ua[2]` | AGND | input | Analog reference |
| `ua[3]` | CAP | input | Optionally connected to AGND through a small capacitor (picofarads) |
| `ua[4]` | Vin | power | Supply for the inverter block, 0.8 V to 1 V |
| `ua[5]` | GND | ground | Return for the inverter block |

The digital inputs `ui_in`, `uio_in` and `rst_n` are not connected to anything inside the project. The only digital input used is `clk`.

## Results

Output voltage: about 1.3 V with a 0.8 V supply on Vin. The design was dimensioned for a 2.56 MHz clock.

## Layout Strategy

- **Standard cells only:** the amplifier and the drivers are placed from `sky130_fd_sc_hd` cells, so no custom transistors are drawn.
- **Separate inverter supply:** the VPWR rail of the inverter block is brought out on `ua[4]` and its VGND rail on `ua[5]`, so the block runs at 0.8 V to 1 V instead of the 1.8 V digital supply.
- **Parallel drivers:** several tristate inverters are wired in parallel to supply enough current to the output.
- **Unused digital pins:** `uo_out[7:0]`, `uio_out[7:0]` and `uio_oe[7:0]` are tied to VGND through a metal 3 bar along the top edge of the tile so they do not float. With `uio_oe` low, all bidirectional pins stay configured as inputs.
- **Black-box top level:** the Verilog top level `tt_um_regulated_pump` is an empty black box, which is the normal arrangement for an analog submission.

## Current Status

In the committed GDS, `ua[1]` through `ua[5]` are connected to the circuit, but `ua[0]` (Out) carries only the template pin stub and is not routed to any net. The output is therefore not reachable on this revision of the layout.

## How to Test

Power the tile the usual way. No register writes or input patterns are needed.

1. Set the Tiny Tapeout board clock to 2.56 MHz, the rate the design was dimensioned for.
2. Apply a supply between 0.8 V and 1 V on `ua[4]` (Vin) and tie `ua[5]` (GND) to the ground of that supply.
3. Build a voltage divider to set the reference point on `ua[1]` (VIM), which the circuit compares against `ua[2]` (AGND).
4. If needed, connect a small capacitor, in the picofarad range, between `ua[3]` (CAP) and `ua[2]` (AGND).
5. Measure the output directly on `ua[0]` (Out) with a scope or multimeter.

## External Hardware

- A voltage divider that sets the reference point VIM (`ua[1]`).
- A supply between 0.8 V and 1 V for Vin (`ua[4]`).
- Optionally, a small capacitor (picofarads) between CAP (`ua[3]`) and AGND (`ua[2]`), only if it is needed.

## Repository Structure

- `src/project.v`: Tiny Tapeout wrapper module (empty black box).
- `gds/`: final GDS file.
- `lef/`: LEF abstract for the Tiny Tapeout flow.
- `info.yaml`: project metadata and pinout.
- `docs/info.md`: project datasheet.

## Acknowledgments

Developed at the Faculty of Engineering Mexicali, Universidad Autónoma de Baja California (UABC). Thanks to SkyWater and Tiny Tapeout for enabling open-source silicon fabrication.

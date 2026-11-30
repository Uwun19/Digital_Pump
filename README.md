![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg)

# Standard Cells Regulated Pump

A fully digital regulated charge pump for SKY130, built only from standard cells and implemented as a custom analog layout for Tiny Tapeout. A ping-pong voltage doubler is driven by a non-overlapping clock stage whose tristate outputs are controlled by an inverter-based amplifier, so the output is regulated from a 0.8 V supply to about 1.3 V.

## General Description

This repository contains the design files for a regulated voltage pump made entirely of `sky130_fd_sc_hd` standard cells. A ping-pong voltage doubler boosts the supply, and a regulation loop built from an inverter amplifier decides how much drive the pump receives. The amplifier compares a reference point (VIM), taken from an external voltage divider, against AGND, and its output controls the tristate inverters (`sky130_fd_sc_hd__einvn_8`) at the output of the non-overlapping clock (NOC) stage. Several inverters are wired in parallel so the drivers can supply enough current to the output.

The inverter block does not run from the 1.8 V digital supply. Its supply rail is brought out on `ua[4]` (Vin) and its ground on `ua[5]` (GND), and Vin must be between 0.8 V and 1 V.

## Academic Motivation

The design combines ideas from two IEEE TCAS-II briefs:

- Z.

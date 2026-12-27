# Repairing the Anker 655 USB-C Hub (8-in-1) cable with a donor dongle cable

**Product:** Anker 655 USB-C Hub (8-in-1), 100W Power Delivery  
**Model (product and board):** A8382

![Hub label](images/hub-label.jpg)

The captive USB-C cable on my hub broke. I rebuilt it with the cable from a Gojodoq dongle. This post shares the pad map as a starting point for your own repair.

> **Warning:** Wire colours are not a standard. Measure your own donor from plug pin to wire end. Check your board too, because revisions may differ. A short on VBUS or VCONN can damage your hub or computer.

## The board

![Board overview](images/board-overview.jpg)

The cable pads are next to the USB-C port, at the lower right of this photo.

| Side A pads | Side B pads |
|---|---|
| ![Side A pads](images/side-a-board.jpg) | ![Side B pads](images/side-b-board.jpg) |

Pads are numbered top to bottom. `SA1` means side A, pad 1.

## Schematic

![Wiring schematic](images/schematic.png)

**(A)** and **(B)** are wire groups inside the donor cable, not board sides. Pins B6 and B7 are not connected on the donor.

| Signal | Meaning |
|---|---|
| VCC / VBUS | Power |
| GND | Ground and shield |
| D+ / D− | USB 2.0 data |
| TX / RX | High-speed data (USB 3 and video) |
| CC | Plug detection and power negotiation |
| VCONN | Power for chips in the plug or cable |
| SBU1 / SBU2 | Sideband, used by HDMI (AUX channel) |

## How the map was worked out

1. Number the board pads and check which PCB traces run as pairs.
2. Match those pads to USB-C pins using the standard pairs.
3. Measure continuity from each donor plug pin to its wire.
4. Join board and donor by **pin number**, never by colour.

## Soldering tips

- Solder in stages and test each one: power, CC and D+/D−; then TX/RX; then SBU; then VCONN.
- Keep each pair twisted and the exposed ends short.
- Check for shorts before plugging in.
- Add strain relief so the joints don't carry any pull.

## Test results

| Feature | Result |
|---|---|
| USB PD charging | works |
| USB 2.0 | works |
| USB 3 | works at 5 Gb/s with a USB 3.2 Gen 1 flash drive |
| USB 3.2 Gen 2 | works |
| Ethernet | linked at 5 Gb/s |
| HDMI | works |
| 10 Gb/s device | Works |
| Charging at 100W | Works |

The donor cable may not be rated for 100W. Check for heat before using a high-wattage charger.

Note: macOS lists **Anker USB-C Hub Device** at 480 Mb/s. That is normal. Check the speed of the device you plugged in.

## Disclaimer

This is a personal repair log, not affiliated with Anker. Use it at your own risk.
when i ask anker support for the pinout, they refused it. Fuck you !!!

and never mind, i reverse engineer my self.

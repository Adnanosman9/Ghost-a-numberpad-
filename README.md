# Ghost 

This is a simple mini keyboard but with a rotery encoder and a big display. 

This has 19 keys (yes not too small)

## Summary of specs

- Brain - It has a pico as braim as it has enough pins for a larg keybord
- Firmware - I used QMK MSYS to built firmware
- Keys - It has 19 keys 
- display - I used an 1.3" OLED display 
- Rotary Encoder - EC11J0924411

## Layout

This keyboard is built in a random style, I don't even know what did I follow. 

The layout was built using [Keyboard Laoyt Editor](https://www.keyboard-layout-editor.com/#/)

![alt text](images/image.png)

Compulsory sketch for this layout was geenrated with [swillkb](http://builder.swillkb.com/)


## The board

The board schematic and PCB is made in KiCAD 10.

Tried to keep all files minimalistic and easy to understand.

### Schematic 

![alt text](images/image-16.png)


The schematic has all the details you need to understand it.

### PCB

The board is made in PCB editor of KiCAD

The layout is arranged using Keyboard plugin of KiCAD

The board has 2 layers.

![alt text](images/image-17.png)

![alt text](images/image-18.png)

## The enclosure

The case to hold the keyboard is built using Fusion 360

This keyboard uses sandwich mount mechanism.

The wall of the case is 5mm (2mm inner edge and 3mm outer edge)

It has 3 parts

- Case
- Switch layer: The layer that holds the PCB hanging with switches attached
- Top layer: The layer that holds the switch layer attached with the case.


To attach all parts, I used M2 heat inserts to insert M2 screws.

![alt text](images/image-12.png)

### Case

![alt text](images/image-19.png)

### Switch layer

![alt text](images/image-20.png)

### Top Layer

![alt text](images/image-21.png)

## BOM

| Type | Product | Reason | Link | Number | Price (in USD) |
| :--- | :--- | :--- | :--- | :--- | ---: |
| MCU | Raspberry Pi Pico | This is the main head | [RoboticsBD](https://store.roboticsbd.com/raspberry-pi/1599-raspberry-pi-pico-robotics-bangladesh.html) | 1 | $7 |
| Switches | Outemu Red | Main switch of the keyboard | [fancykeebs](https://fancykeebs.com/products/outemu-red-switch) | 19 | $3 |
| Diodes | 1N4148 SMD - SOD 123 | For column and row connection | [Daraz](https://www.daraz.com.bd/products/100pcs-schottky-diodes-smd-diode-0805-sod-123-1n5819-1n4007-1n4148-sod123-sod-323-1206-1n4148ws-1n5819ws-b5819ws-sod323-i1613397264-s12729157906.html?) | 1 | $3 |
|Display | 1.3 inch oled | Display of this keyboard | [RoboticsBD](https://store.roboticsbd.com/display/1064-13-inch-i2c-oled-display-module-4pin-blue-robotics-bangladesh.html) | 1 | $4 |
|Encoder | EC11 Rotary Encoder | Volume/scroll knob | [Octopart](https://octopart.com/part/alps/EC11J0924411) | 1 | $3 |
| PCB | JLCPCB | To hold the keys | [JLCPCB](https://jlcpcb.com/) | 1 | $20 (including shipping) |
| Physical parts | Locally printed | Main case | - | Case, Top, and switch layer | $10 (expected) |
| Screws | M2x12 mm | To hold all the printed parts together | [BDTronics](https://www.bdtronics.com/m2-carbon-steel-phillips-ultra-thin-flat-head-screw.html) | 4 (minimum 10 pieces order) | $1.00 |
| Screws | M2x5 | TO hold the display | [Daraz](https://www.daraz.com.bd/products/20pcs-black-carbon-steel-hex-socket-screw-set-m2-m3-m4-m5-flat-head-allen-bolts-for-electronics-precision-assembly-i569637634-s2618263225.html?) | 4 (minimum 20p order) | $2 |
| **Total** | | | | | **$53** |



# Tool summery and inspiration

This keyboard is a hobby project I made to build it with a display

Tools I have used
- [KiCAD](https://www.kicad.org/)
- [Fusion 360](https://www.autodesk.com/products/fusion-360/overview)
- [Keyboard Laoyt Editor](https://www.keyboard-layout-editor.com/#/)
- [swillkb](http://builder.swillkb.com/)

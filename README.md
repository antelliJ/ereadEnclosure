# ereader Enclosure
An expansion on [my ereader project](https://github.com/antelliJ/EPUB-Ereader) made using the arduino framework, and rendering using GxEPD2 on an ESP-32 S3

<img width="339" height="193" alt="Screenshot 2026-11-01 192144" src="https://github.com/user-attachments/assets/d7a369c4-2a89-4849-8b95-47265f1eaa66" />


## Purpose
I found that my existing enclosure was just really bulky since it was all connected through jumper cables, and since I was using an old DVD player (Philips PET741M/37) as still had lots of empty room. When I got my hands on a commercial ereader I realized that I could definitely make it smaller so it would be more comfortable to carry around, and that's where I decided to make a board to make it much more compact.


## Usage and info
Charging and data goes through a single usb c cable, an improvement frmo before where there was the port to charge, and 2 ports on the esp32 for jtag and usb. I guess those are still available, especially if you want jtag, you'd just need to remove the enclosure. But uploading and charging should be able to be done, this time also at the same time since it is using an MCP733871 which supports load sharing for powering the system and charging the battery

The schematic uses pin headers as placeholders for things like the switch and SPI sd card module, so ensure you choose what you need when designing it.

### Expanded PCB
[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2FantelliJ%2FereadEnclosure%2Ftree%2Fmain%2FPCB%2FPCB-Expanded)
<img width="526" height="418" alt="Screenshot 2026-11-01 194429" src="https://github.com/user-attachments/assets/12c62f89-4b3e-4850-b5e1-f8bc8bca0363" />

<img width="722" height="677" alt="Screenshot 2026-11-01 194445" src="https://github.com/user-attachments/assets/b37eb141-a059-41cd-b788-a3673929ef86" />


### Minimal PCB
(reduces production price and overall footprint. This is the version used in the BOM below)
[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2FantelliJ%2FereadEnclosure%2Ftree%2Fmain%2FPCB%2FPCB-Minimized)
<img width="270" height="322" alt="Screenshot 2026-12-05 215208" src="https://github.com/user-attachments/assets/1877fb66-04d0-491c-8432-52c865c254ee" />

<img width="475" height="419" alt="Screenshot 2026-12-05 215237" src="https://github.com/user-attachments/assets/b341324f-513c-4e52-b918-02816ac24436" />



### File structure
`\PCB\` includes files relevant for the schematic, PCB design, and manufacturing. 
<br></br>
    `\PCB\production\` are the files used for PCB manufacturing
<img width="3508" height="2480" alt="schematic v2" src="https://github.com/user-attachments/assets/38882b63-2ebc-4dbc-b288-1006230479c2" />


`\3dModel\` is intended for all 3d printed related files.
<br></br>
    `\3dModel\editable\` contains the editable files made in freecad for the enclosure

<br></br>
    `\3dModel\printable\` contains the print ready files as a `.3mf` file


`\Code\` Is a copy of the original repository. 
you can learn more about it [here](https://github.com/antelliJ/EPUB-Ereader)

It uses the GxEPD2 library to drive the display using SPI, using the arduino framework since that is what I am most comfortable with.

## Bill of Materials
A nicely formatted excel sheet is provided at `\PCB\PCB-Minimized\production\ereader-bom.xlsx` with a few more comments. 
The below is just a static version of that...

| Designator             | Footprint                                        | Quantity | Price (USD)     | Value                       | LCSC Part #                                           | Alt Site                                                                                                       | Comments                                                                             |
| ---------------------- | ------------------------------------------------ | -------- | --------------- | --------------------------- | ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| ~~BT1~~                    | ~~BatteryHolder_Lipo~~                               | 1        |                 | ~~Battery_Cell~~                |                                                       |                                                                                                                | I plan on just wiring it with a li-ion battery I have sitting |
| C1                     | 603                                              | 1        |                 | 10uF                        | C15850                                                |                                                                                                                | Usually Provided with the MCP73871 module                |
| J1                     | PinHeader_2x04_P2.54mm_Vertical                  | 1        | 0.6             | EPD-4.2in - 2x04 pins       | C55829516                                             |                                                                                                                |(included with the epd screen)|
| J2                     | Molex_PicoBlade_53047-0810_1x08_P1.25mm_Vertical | 1        | 1.98            | remote connector            | C240845                                               |                                                                                                                |                                                                                      |
| J3                     | USB_C_Receptacle_GCT_USB4085                     | 1        | 1.44            | USB_C_Receptacle_USB2.0_14P | C2765186                                              |                                                                                                                | I'm like 99% sure the C2988369 works identically and is cheaper, its on the schematic's footprint too but I didn't realize it was slightly different. The footprint is also 16p but only 14 are used (why it says 14p, that was an annoying burst of fear trying to figure that out)|
| J4                     | SPI-microsd-1x06                                 | 1        | 1.79            | SPI Micro SD card slot      |                                                       | [https://www.aliexpress.com/item/1005008633757049.html](https://www.aliexpress.com/item/1005008633757049.html) | many of these ali express products are clones so find whichever make sthe most sense. I am supplying myself |
| R1, R2                 | 603                                              | 2        | 0.16            | 5.1k                        | C23186                                                |                                                                                                                |Request 5v. I am supplying myself |
| SW1                    | PinHeader_1x03_P2.54mm_Horizontal                | 1        |                 | SW_SPDT                     | FILLER                                                |                                                                                                                | Not actually a header but a standard switch with through-hole pins. I am supplying myself                                |
| U1                     | ESP32-S3-DevKitC                                 | 1        | 5.81            | ESP32-S3-DevKitC            |                                                       | https://www.aliexpress.com/item/1005007319706057.html                                                          | Standard s3 devkit. I am supplying myself                                                                   |
| U2                     | MCP73871                                         | 1        | 3.28            | MCP73871                    |                                                       | https://www.aliexpress.com/item/32779467674.html                                                               | Battery Charger that works under load                                                |
| U3                     | Buck Boost 3v3                                   | 1        | 1.12            | Buck Boost Converter        |                                                       | https://www.aliexpress.com/item/1005006289357253.html                                                          |I am supplying myself|
| (not on pcb)           | 1                                                | 14.76    | 4.2" epd screen |                             | https://www.aliexpress.com/item/1005008461198386.html |                                                                                                                |I am supplying myself |
| (not on pcb)           | 1 |     | Philips PET741M/37 remote | |  |                                                                                                                |For the firmware to work as is salvage a remote from an old PET741M/37 portable dvd player (or similar). This is supplied by myself |                        |                                                  |          |                 |                             |                                                       |                                                                                                                |                                                                                      |
| PCB                    |                                                  | 5        | 2               | JLCPCB                      |                                                       |                                                                                                                |                                                                                      |
|                        |                                                  |          |                 |                             |                                                       | [JLCPCB](https://jlcpcb.com/)                                                                                  |                                                                                      |
| Total Components Price |                                                  | 32.94    |                 |                             |                                                       |                                                                                                                |

A 10k thermistor is also used by the MCP73871 (if temperature sensing is desired, but I think that logic has to be manually connected? it isn't so I don't think it would be useful to put one there) alongside a capacitor (that one seems a bit more important, but a smaller cap seems to be viable since power is continuously coming over usb), which is usually given with the module.

## References
A lot of things were picked up on the way of creating this project spontaneously

used [Table to Markdown](https://tabletomarkdown.com/convert-spreadsheet-to-markdown/) to make the above BOM in the readme

There is some AI usage in the original E-reader project code, as follows:
- Code autocomplete and debugging
- AI explanations for unfamiliar C++ concepts
- Drafting PlatformIO calls for building

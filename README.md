# Project 1 | LED Torch

A simple and elegant LED torch circuit designed with KiCad. This project demonstrates a basic LED flashlight circuit powered by a CR2032 coin cell battery.

## Project Information

- **Title:** Project 1 | LED Torch
- **Designer:** Matthew Learning
- **Company:** Verdiq Ltd
- **Date:** 2025-11-26
- **Revision:** 1
- **KiCad Version:** 9.0.0

## Circuit Description

This is a simple LED torch circuit consisting of:

- **LED (D1):** 5mm LED for illumination
- **Resistor (R1):** Current limiting resistor
- **Switch (SW1):** DPDT push button switch (Omron B3F-50xx compatible)
- **Battery (BT1):** CR2032 coin cell battery holder (Keystone 1058)

The circuit operates by connecting the LED in series with a current-limiting resistor to the battery when the switch is pressed, providing a simple on/off flashlight functionality.

## Circuit Schematic

![PCB Schema](images/PCB%20Schema.png)

*Schematic diagram showing the LED torch circuit connections*

## PCB Layout

![PCB Layout](images/PCB%20Layout.png)

*PCB layout design showing component placement and copper traces*

## 3D Views

### Front View
![PCB 3D View - Front](images/PCB%203D%20View%20-%20Front.png)

*3D rendering of the PCB front side showing the LED and switch*

### Back View
![PCB 3D View - Back](images/PCB%203D%20View%20-%20Back.png)

*3D rendering of the PCB back side showing the battery holder*

## Components

| Reference | Component | Footprint | Description |
|-----------|-----------|-----------|-------------|
| D1 | LED | LED_THT:LED_D5.0mm | 5mm Through-Hole LED |
| R1 | Resistor | Resistor_THT:R_Axial_DIN0204_L3.6mm_D1.6mm_P7.62mm_Horizontal | Current limiting resistor |
| SW1 | DPDT Switch | Button_Switch_THT:SW_SPST_Omron_B3F-50xx | Push button switch |
| BT1 | CR2032 Battery | Battery:BatteryHolder_Keystone_1058_1x2032 | Coin cell battery holder |

## Features

- **Compact Design:** Small form factor suitable for portable use
- **Simple Circuit:** Easy to understand and build for beginners
- **Low Power:** Uses a single CR2032 battery for long operation
- **Through-Hole Components:** Easy to solder for DIY assembly

## Assembly Instructions

1. **Solder the Resistor (R1):** Start with the flattest component
2. **Solder the LED (D1):** Note the polarity - longer lead is positive (anode)
3. **Solder the Switch (SW1):** Ensure proper alignment
4. **Solder the Battery Holder (BT1):** Pay attention to polarity markings
5. **Insert CR2032 Battery:** Positive side facing up
6. **Test:** Press the switch to verify LED illumination

## Usage

1. Insert a CR2032 coin cell battery into the battery holder
2. Press and hold the switch to turn on the LED
3. Release the switch to turn off the LED

## Files Included

- `Project 1 Led Torch.kicad_pro` - KiCad project file
- `Project 1 Led Torch.kicad_sch` - Schematic file
- `Project 1 Led Torch.kicad_pcb` - PCB layout file
- `images/` - Directory containing project images

## Design Files

This project was designed using KiCad EDA. You can open and modify the design files with KiCad 9.0.0 or later.

## License

This project is open source and available for educational and personal use.

## Author

**Matthew Learning**  
Verdiq Ltd

---

*For questions or feedback, please open an issue in the repository.*

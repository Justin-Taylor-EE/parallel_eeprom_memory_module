# parallel_eeprom_memory_module

A parallel memory module using the AT28C256-15PU parallel EEPROM chip. The module uses indicator LEDs to show memory contents and addresses being accessed. Addresses are loaded in via 2 cascaded shift registers in order to lower the pins used for a device accessing the memory module but still display the address via the LEDs.  

## Features
  - 32 KB of non-volatile storage on an AT28C256 in a 28-pin DIP socket
  - 15-bit address (A0–A14) loaded serially using only 3 pins (data, clock, clear)
  - 8-bit parallel data bus (D0–D7)
  - 23 indicator LEDs: 15 for the address lines and 8 for the data lines
  - Single 2×10 pin header for power, data, control and the serial address lines

## Indicator LEDs
Each address and data line drives an LED through a 1 kΩ resistor to ground, so an LED is lit when its line is high. The address LEDs show the current contents of the shift registers, and the data LEDs show whatever is on the data bus, whether it's being written by the host or output by the EEPROM during a read.

## Pins
| Pin | Signal                | Pin | Signal                 |
|-----|-----------------------|-----|------------------------|
| 1   | VCC (+5V)             | 2   | NC                     |
| 3   | DATA BIT 0            | 4   | NC                     |
| 5   | DATA BIT 1            | 6   | NC                     |
| 7   | DATA BIT 2            | 8   | /OUTPUT ENABLE         |
| 9   | DATA BIT 3            | 10  | /CHIP ENABLE           |
| 11  | DATA BIT 4            | 12  | /WRITE ENABLE          |
| 13  | DATA BIT 5            | 14  | SERIAL ADDRESS DATA    |
| 15  | DATA BIT 6            | 16  | SERIAL ADDRESS CLOCK   |
| 17  | DATA BIT 7            | 18  | /SERIAL ADDRESS CLEAR  |
| 19  | GND                   | 20  | NC                     |

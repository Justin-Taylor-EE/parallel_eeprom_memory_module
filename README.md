# parallel_eeprom_memory_module

A parallel memory module using the AT28C256-15PU parallel EEPROM chip. The module uses indicator LEDs to show memory contents and addresses being accessed. Addresses are loaded in via 2 cascaded shift registers in order to lower the pins used for a device accessing the memory module but still display the address via the LEDs.  

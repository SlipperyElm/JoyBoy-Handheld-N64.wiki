* ROM dumper
  * Read N64 cartridge data via Raspberry Pi
  * Initial implementation reads up to 16 MB (1 ROM bank)
  * Expand read-capability to 64 MB (4 ROM banks) with memory-mapping/bank-switching
  * Read data into emulator compatible ROM file
* ROM writer
  * Manages ROM file save state on Raspberry Pi
  * Writes save data to N64 cartridge
* File storage
  * Optionally copy ROM file to SSD for quicker game boot-up
* System startup 
  * Boot into JoyBoy system
  * Hides Raspberry Pi functionality from user
* Peripherals
  * Input controls
  * Display screen
  * HDMI
  * USB-C
 


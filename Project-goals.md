* ROM dumper
  * Read N64 cartridge data via Raspberry Pi
  * Initial implementation reads up to 16 MB (1 ROM bank)
  * Expand read-capability to 64 MB (4 ROM banks) with memory-mapping/bank-switching
  * Read data into emulator compatible ROM file
  * Error handling
  * Handle/document cartridge-specific nuances

* ROM writer
  * Manages ROM file save state on Raspberry Pi
  * Writes save data to N64 cartridge
  * Implement mechanism for various save-types (EEPROM/SRAM/FLASH)

* File storage
  * Optionally copy ROM file to SSD for quicker game boot-up
  * Enable users to manage ROM file storage
    * Game meta-data

* Load ROM
  * Enable loading ROM's stored in SSD storage

* Cartridge detection
  * Should not prohibit system use
  * Enable cartridge hot-swapping

* System startup 
  * Boot into JoyBoy system
  * Hides Raspberry Pi functionality from user
  * Handle unexpected errors
    * Failed SD card
    * Corrupted ROM
  * Fallback/debug mode

* Peripherals
  * Input controls
  * Display screen
  * HDMI
  * USB-C

* Projector

* Haptics

* Multiplayer functionality
  * Enable inter-device connectivity for multiplayer play
 


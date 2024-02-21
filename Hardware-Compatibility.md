Alternatively titled "Can I use CRSF for Arduino on my development board?"  
To that, I say "Yes, but..."

## Minimum requirements

Your hardware `MUST` meet these requirements if you wish to use CRSF for Arduino:

- Core Clock Speed: 48 MHz (or faster).
- CPU: ARM Cortex M0+ (or later).
- Flash Memory: 32 KB (or more).
- UART Baud rate: 420,000 (target `MUST` be capable of _at least_ 400,000).

## The Compatibility Table

CRSF for Arduino comes with a "compatibility check" (Henceforth referred to as the ["Compatibility Table"](https://github.com/ZZ-Cat/CRSFforArduino/blob/Main-Trunk/src/hal/CompatibilityTable/CompatibilityTable.hpp)) to ensure the target hardware (EG your development board) meets or exceeds the _minimum_ requirements.

This is something of a first for any "Arduino Library", and the intention here is to set a minimum bar in-firmware for targets that _do_ work with CRSF for Arduino and simultaneously filter out the ones that don't.  
There are numerous reasons for a given target being incompatible, and most cases, it's legacy hardware with 8\~16 MHz core clock and around 16 KB (or less) of flash memory. The issue with the core clock translates _directly_ to CRSF for Arduino being unable to communicate to your receiver at the required 400K baud rate.  
Memory incompatibility comes down to the simple fact that there isn't enough memory available on the target hardware for any firmware that uses CRSF for Arduino. CRSF for Arduino, at _bare minimum_ (IE Configured to _exclusively_ use RC Channels alone) has a memory footprint of around 20\~25 KB. Even on targets with 32 KB of flash memory, this equates to 63\~78 % of all available memory, which `MAY NOT` be sufficient for _all_ use cases that CRSF for Arduino is capable of.

## Is my device compatible

CRSF for Arduino is compatible with a diverse range of targets that are from the following architectures:

- ESP32
- RP2040
- SAMD21, SAMD5x and SAME5x
- STM32
  - F103
  - F4xx
  - F7xx
  - H7xx
- Teensy 3.x
  - **NB:** You `SHOULD NOT` use Teensy 3.x boards for new projects, as these have been discontinued by the manufacturer.  
    Support for Teensy 3.x boards is limited and _may_ be removed in the next `MAJOR` release.  
    Instead, you `SHOULD` use Teensy 4.x or later.
- Teensy 4.x
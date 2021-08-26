# A not complete list of Teensyduino macros

*   ARDUINO\_ARCH\_AVR - Avr Architecture / (all Teensy \< 3.0)
*   TEENSYDUINO=Version - Is a Teensy + gives TD version
*   KINETISL - Teensy LC 
*   KINETISK - All Teensy 3.x
*   \_\_MK20DX128\_\_ - Teensy 3.0
*   \_\_MK20DX256\_\_ - Teensy 3.1, 3.2
*   \_\_MK64FX512\_\_ - Teensy 3.5
*   \_\_MK66FX1M0\_\_ - Teensy 3.6
*   \_\_IMXRT1062\_\_ - all Teensy 4.x + Teensy 4 MM
*   ARDUINO\_TEENSY2 - Teensy 2
*   ARDUINO\_TEENSY30 - Teensy 3.0
*   \[...\]
*   ARDUINO\_TEENSY40 - Teensy 4.0
*   ARDUINO\_TEENSY41 - Teensy 4.1
*   ARDUINO\_TEENSYMM - Teensy 4 MM
*   NUM\_DIGITAL\_PINS
*   NUM\_ANALOG\_INPUTS
*   LED\_BUILTIN - default 13
*   BUILTIN\_SDCARD - defined on boards with SD slot
*   ARM\_DWT\_CYCCNT - ARM cycle counter
*   \[...\]  TODO

Audio Library:

*   AUDIO\_BLOCK\_SAMPLES - default 128 (Teensy LC: 64) - Number of samples per audio block.
*   AUDIO\_SAMPLE\_RATE\_EXACT - default 44.100f (T4), 44117.64706 (Teensy LC + Teensy 3.x)
*   MAX\_AUDIO\_MEMORY

USB Modes:

*   USB\_SERIAL
*   USB\_KEYBOARDONLY
*   \[...\]  TODO
* All Teensy boards are factory tested and loaded with a simple BLINK sketch before packaged
* As shipped this sketch is not USB Serial active and will not present as such on connecting to PC
* The first programming of a Teensy board takes a Button Press
* The Button on the Teensy is to enter Program mode, it is not a Reset button
* Pressing the Button puts the Teensy into a HID mode to present a link to program the Teensy
* Reference cards can be found here https://www.pjrc.com/teensy/pinout.html
* Datasheets can be found here https://www.pjrc.com/teensy/datasheets.html

**Key Features**

|Board     |Controller     |Core           |  RAM   |Flash  |
|----------|---------------|---------------|-------:|------:|
|Teensy LC | MKL26Z64VFT4  | ARM Cortex M0+| 8kB    | 62kB  |
|Teensy 3.2| MK20DX256VLH7 | ARM Cortex M4 | 64kB   | 256kB |
|Teensy 3.5| MK64FX512VMD12| ARM Cortex M4F| 256kB  | 512kB |
|Teensy 3.6| MK66FX1M0VMD18| ARM Cortex M4F| 256kB  | 1024kB|
|Teensy 4.0| IMXRT1062DVL6A| ARM Cortex M7 | 1024kB | 1984kB|
|Teensy 4.1| IMXRT1062DVL6A| ARM Cortex M7 | 1024kB | 7936kB|
|Teensy MM | IMXRT1062DVL6A| ARM Cortex M7 | 1024kB | 16128kB|

**Early Teensy 1 and 2 are 8bit AVR type microcontrollers**

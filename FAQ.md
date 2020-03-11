### My Teensy won't communicate via USB Serial
- Cables
  - Did you check your cable? There are a lot of charge only cables out there which have no communication lines
  - NOTE: good cables go bad
  - Teensy 4.x uses 480 Mbps USB unlike prior Teensys that only have to work at 12 Mbps. So, cheap/bad cables which worked fine on T3.x might fail with a T4.x
- Sketch
  - Do you wait for an established USB connection before sending data (see here for details [[Serial]])

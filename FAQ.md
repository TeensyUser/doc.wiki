* [My Teensy won't communicate via USB Serial](#FAQ1)  
* [My Teensy doesn't Show up as Serial Device](#FAQ2)
* [Printing floats with printf doesn't work on my TeensyLC](#FAQ3)


[//]:#(======================================================================================================)
### <a name='FAQ1'></a> My Teensy won't communicate via USB Serial
- Cables
  - Did you check your cable? There are a lot of charge only cables out there which have no communication lines.  
    **NOTE:** good cables can go bad.
  - Teensy 4.x uses 480 Mbps USB unlike prior Teensys that work at 12 Mbps. So, cheap/bad cables which worked fine with a T3.x might fail with a T4.x.
- Sketch
  - Did you wait for an established USB connection before sending data (see [here](../Serial) for details)?
 

[//]:#(======================================================================================================)
### <a name='FAQ2'></a> My Teensy doesn't Show Up as Serial Device

TBD


[//]:#(======================================================================================================)
### <a name='FAQ3'></a> Printing floats with printf doesn't work on my TeensyLC

TBD

[//]:#(======================================================================================================)
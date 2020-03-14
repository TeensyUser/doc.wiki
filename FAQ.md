<details>
<summary>Serial</summary>
  <ul>
    <li><a href="#SERIAL_1">My Teensy won't communicate via USB Serial</a></li> 
    <li><a href="#SERIAL_2">My Teensy doesn't Show Up as Serial Device</a></li> 
    <li><a href="#SERIAL_3">Printing floats with printf doesn't work on my TeensyLC</a></li>  
  </ul>
</details>  
<details>
<summary>Uploading</summary>
  <ul>
    <li><a href="#UPL_1">Is there a command line uploader?</a></li> 
    <li><a href="#UPL_2">How to upload over the air (OTA)?</a></li> 
  </ul>
</details>

***
[//]:#(======================================================================================================)
### <a name='SERIAL_1'></a> My Teensy won't communicate via USB Serial
- Cables
  - Did you check your cable? There are a lot of charge only cables out there which have no communication lines.  
    **NOTE:** good cables can go bad.
  - Teensy 4.x uses 480 Mbps USB unlike prior Teensys that work at 12 Mbps. So, cheap/bad cables which worked fine with a T3.x might fail with a T4.x.
- Sketch
  - Did you wait for an established USB connection before sending data (see [here](../Serial) for details)?
 
***********************************************
### <a name='SERIAL_2'></a> My Teensy doesn't Show Up as Serial Device
TBD

***********************************************
### <a name='SERIAL_3'></a>Printing floats with printf doesn't work when using size optimizing
The code required for the printf type of functions gets very large when you use floating point numbers. If you set the Optimize option to 'Smallest Code', the linker uses a reduced sets of standard libraries which do not implement printf for floats.   
**Note:** TeensyLC uses 'Smallest Code' as default.  
https://forum.pjrc.com/threads/59851-Problem-with-compiler-optimisatioon-and-sprintf?p=231902#post231902

***********************************************
### <a name='UPL_1'>Is there a command line uploader?
Yes, [here](https://www.pjrc.com/teensy/loader_cli.html) you find some information about the usage and installation. Sources can be found [here](https://github.com/PaulStoffregen/teensy_loader_cli).   
**Note:** Looks like the CLI can only program Teensies in usb serial mode without pressing the program button. For USB modes you need to start the bootloader by pressing the programming button first. (Please remove this remark if it is fixed already)

***********************************************
### <a name='UPL_2'>How do I upload firmware over the air (OTA)?
TBD

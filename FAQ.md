<details>
<summary>SD Cards</summary>
  <ul>
    <li><a href='#SD1'>SD Shields</a></li>
    <li><a href='#SD2'>Teensy 3.5, 3.6: BUILTIN_SDCARD</a></li>
    <li><a href='#SD3'>Teensy 4.0: BUILTIN_SDCARD</a></li>
    <li><a href='#SD4'>SD Card does not work as expected</a></li>
  </ul>
</details>

<details>
<summary>USB Serial Communication</summary>
  <ul>
    <li><a href="#SERIAL_1">My Teensy won't communicate via USB Serial</a></li> 
    <li><a href="#SERIAL_2">My Teensy doesn't Show Up as Serial Device</a></li> 
    <li><a href="#SERIAL_3">Printing floats with printf doesn't work on my TeensyLC</a></li>  
    <li><a href="#SERIAL_4">Windows screwed up my ports, how do I recover?</a></li>
  </ul>
</details>  
<details>
<summary>Uploading Firmware</summary>
  <ul>
    <li><a href="#UPL_1">Is there a command line uploader?</a></li> 
    <li><a href="#UPL_2">How do I upload firmware over the air (OTA)?</a></li> 
    <li><a href="#UPL_3">Can I upload firmware from within my PC application?</a></li> 
    <li><a href="#UPL_4">Can I read the firmware back from a Teensy</a></li> 
    <li><a href="#UPL_5">Why do I need to press the program button to upload</a></li>
  </ul>
</details>
<details>
<summary>Miscellaneous</summary>
  <ul>
    <li><a href="#MISC_1">How can I read the serial number from code</a></li>   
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

### <a name='SERIAL_4'>Windows screwed up my ports, how do I recover?
Windows stores some information like the port number it assigned to which combination of VID/PID/MI/SN of the device. This allows devices like Teensies to automatically get the same port number after rebooting or changing the hub port you connected it to. Sometimes (seldom) Windows screws up this information and gets confused. 

- It might assign the same port number to more than one device
- It might not detect your device correctly. 

Usually you can detect this error condition in the device manager where it marks those ports with a yellow warning sign. In those cases try to uninstall the device. Use the key combination WIN & BREAK to open control panel, look for the device in the device manager, right click and uninstall. After that remove the device from your usb hub and reconnect. 

***********************************************
### <a name='UPL_1'></a>Is there a command line uploader?
* Yes, [here](https://www.pjrc.com/teensy/loader_cli.html) you find some information about the usage and installation of the PJRC CLI. Sources can be found [here](https://github.com/PaulStoffregen/teensy_loader_cli).   
**Note:** Looks like the CLI can only program Teensies in usb serial mode without pressing the program button. For other USB modes you need to first start the bootloader by pressing the programming button. (*Please remove this remark if it is fixed already*)

* [TyTools](https://github.com/Koromix/tytools) also contain a CLI version. 

***********************************************
### <a name='UPL_2'></a> How do I upload firmware over the air (OTA)?

https://forum.pjrc.com/threads/29607-Over-the-air-updates

***********************************************
### <a name='UPL_3'>Can I upload firmware from within my PC application?</a>

For Win10 applications there is [TeensySharp](https://github.com/luni64/TeensySharp) which provides some helper classes to handle the following common tasks:
* Finding all Teensies on the USB tree (get a list with entries for each found board containing its serialnumber and the name of the COM port to which it is connected)
* Provide information when a Teensy is connected or removed from the USB Tree
* Uploading of firmware (hex files) from within the user application.

GitHub: https://github.com/luni64/TeensySharp   
Nuget package: https://www.nuget.org/packages/lunoptics.TeensySharp/

***********************************************

### <a name='UPL_4'>Can I read the firmware back from a Teensy 
No

***********************************************
### <a name='UPL_5'>Why do I need to press the program button to upload</a>
Usually you don't need to press the program button if you use the stock Teensy uploader or external uploaders like [TyTools](https://github.com/Koromix/tytools). Here some trouble shooting recommendations: 

#### Generally
* Make sure you don't have 'No-USB' selected in the USB-Type options. With this setting your Teensy does not appear on the USB bus and can not be reprogrammed without pressing the button. 

* Make sure you don't have another uploader or any other program grabbing the port running in the background. E.g. if you normally use TyCommander and have Teensy.exe running in the background, Teensy.exe will detect a changed firmware and starts uploading it immediately which blocks TyCommander from accessing the board of course. 

* Make sure your sketch doesn't crash the USB Stack. To check, press the button and upload a known good sketch (e.g. blink.ino). If, after you uploaded blink.ino, uploading works without button, it is likely that something is wrong with your sketch. 

#### Windows
* Uninstall ALL serial and ALL HID ports that are not active to get rid of screwed-up ports. (Obviously with Teensy disconnected). See <a href="#SERIAL_4">here</a> for details. 

#### Win7 specifics
* If you set the USB-Type to 'Serial' you need to make sure to have the Serial driver installed (https://www.pjrc.com/teensy/td_download.html). Otherwise, the uploader can not switch your Teensy to bootloader mode. If you don't want to install the driver you need to choose any other USB-Type to allow uploading without pressing the button.

## <a name='SD'></a>SD Card
### <a name='SD1'></a>SD Shields
Arduino - SD shields often have level converters builtin.
These are a) **not needed** as all Teensy 3.x + teensy 4 work with 3.3V and b) lead to problems because the level converters are usually too slow for Teensy.

### <a name='SD2'></a>Teensy 3.5, 3.6: BUILTIN_SDCARD
With the SD Library, use BUILTIN_SDCARD as "pin":
`const int chipSelect = BUILTIN_SDCARD;`

*******

### <a name='SD3'></a>Teensy 4.0: BUILTIN_SDCARD
With the SD Library, use BUILTIN_SDCARD as "pin":
`const int chipSelect = BUILTIN_SDCARD;`

Using the Teensy 4.0 SD card pins:
- [SD-Connector for Teensy 4](https://github.com/TeensyUser/doc/wiki/Useful-Parts#sd-connector-for-teensy-4)
- [Breakout boards for Teensy 4.0 micro-SD reader](https://github.com/TeensyUser/doc/wiki/Teensy-Shields-and-Breakout-Boards)

*******

### <a name='SD4'></a>SD Card does not work as expected
Try to re-format the SD card with the official formatter: https://www.sdcard.org/downloads/formatter/

******************

[//]:#(======================================================================================================)
[//]:#(MISC)
[//]:#(======================================================================================================)
## <a name='MISC'></a>Miscellaneous
### <a name='MISC_1'></a>How can I read the serial number from code
https://github.com/sstaub/TeensyID
*******


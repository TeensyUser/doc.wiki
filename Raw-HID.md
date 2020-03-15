Using Raw HID is very easy. If you want to send data to the PC all you need to do is filling a 64 byte buffer and send it using  `usb_rawhid_send`. Here an example which sends an incrementing value in the first byte of the buffer. 

```c++
uint8_t buf[64];
uint8_t cnt = 0;

void setup()
{ 
}

void loop()
{
   buf[0] = cnt++;
   usb_rawhid_send(buf, 1000);  
   delay(500);
}
```

On the PC side you can use one of the various HID libraries to read the packages from or send packages to the Teensy. 
Here a c# example for Win10 using [Mike ò Brians hidlibrary](https://www.nuget.org/packages/hidlibrary/3.3.24). It looks for a device with the correct VID/PID and selects its RawHID interface. It then waits for HID Reports and prints the first byte on the console. 

```c#
using HidLibrary;
using System;
using System.Linq;

namespace hid2
{    class Program
    {
        static void Main(string[] args)
        {
            var teensy = HidDevices.Enumerate(0x16C0, 0x0486).Where(d => d.Capabilities.Usage == 512).FirstOrDefault();

            while (teensy != null)
            {
                var report = teensy.ReadReport();
                Console.WriteLine(report.Data[0]);
            }
        }
    }
}
``` 
Both, firmware and software can be downloaded from here: https://github.com/TeensyUser/doc/tree/master/examples/HID

Forum posts:
* https://forum.pjrc.com/threads/56963-Teensy-HID-C-project?p=210528&viewfull=1#post210528
***

## Teensy 2

### Teensy hidlisten
Teensy 2 only: https://www.pjrc.com/teensy/hid_listen.html 

### Teensy gateway
![Teensy Gateway](https://user-images.githubusercontent.com/2457514/76708197-3f1b5d00-66f5-11ea-9d32-fe6d9959ffc4.png)

### winhidlisten
![Winhidlisten](https://andreaguila.files.wordpress.com/2015/10/winhidlisten-main-window.png?w=504&h=315)
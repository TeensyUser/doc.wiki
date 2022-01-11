Teensy supports both wired and wireless SPI-based Ethernet solutions like [Wiznet W5500](https://www.pjrc.com/store/wiz820_sd_adaptor.html) (wired) using Arduino's [Ethernet API](https://www.arduino.cc/en/reference/ethernet) and ESP8266 (wifi). The Tennsy 3.5/3.6 and Teensy 4.1 also support native wired Ethernet.

## T3.5/3.6 native Ethernet
![T3.5/3.5 shield](https://forum.pjrc.com/attachment.php?attachmentid=7884&d=1471472457)

In 2016, a few Ethernet shields were provided for the T3.5/3.6 beta testing, see [T3.5/3.6 Ethernet tests](https://forum.pjrc.com/threads/34808-K66-Beta-Test?p=109161&viewfull=1#post109161) using lwIP.

## T4.1 native Ethernet
![T4.1 ethernet](https://forum.pjrc.com/attachment.php?attachmentid=20063&d=1589225052)

In 2020, an Ethernet adapter was provided for the Teensy 4.1, see  [T4.1 Ethernet testing](https://forum.pjrc.com/threads/60532-Teensy-4-1-Beta-Test?p=237096&viewfull=1#post237096).

This [PCB from OSHpark](https://oshpark.com/shared_projects/5epewE3O) allows you to connect the ethernet pins on the Teensy 4.1 to an ethernet cable, via a 2mm pitch breakout cable, buy [Teensy Ethernet kit](https://www.pjrc.com/store/ethernet_kit.html).

## Libraries:
* [NativeEthernet lib](https://forum.pjrc.com/threads/60857-T4-1-Ethernet-Library)
* [QNEthernet](https://github.com/ssilverman/QNEthernet)
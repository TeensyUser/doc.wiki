| Vendor                                                      | Info                                                     | 
|-------------------------------------------------------------|----------------------------------------------------------|
|Sparkfun https://www.sparkfun.com/products/14048/ Fits on top of a Teensy | ![](https://cdn.sparkfun.com//assets/parts/1/1/8/8/0/14113-07.jpg)  | 
|Adafruit https://www.adafruit.com/product/938      | ![](https://cdn-shop.adafruit.com/970x728/938-22.jpg)               |
 
|You can get clones of this display on ebay much cheaper:| https://www.ebay.com/itm/US-SELL-0-9...QAAOSwxzdaHRbO         |


Note, if you have an i2c display, you may need 2 pull-up resistors, one between pin 17 and 3.3v, and the other between pin 18 and 3.3v. Typically a 2.2K resistor is used on Teensy devices.

Teensy sells 320x240 displays in their store, and provides a fast driver for it:
Touch screen: https://www.pjrc.com/store/display_ili9341_touch.html
Non-touch screen, out of stock: https://www.pjrc.com/store/display_ili9341.html
# Feather Wings
These feather wings should work with the Teensy -> Feather adapter
- [Adafruit: Teensy -> Feather Adapter](https://www.adafruit.com/product/3200) (includes LIPO charger)

## Teensy 3.1/3.2 and Feather compatibility
- The Feather adapter was designed around the Teensy 3.1/3.2 boards;
- The original feather adapter had an issue in that lipo battery was connected to the real time clock battery (*Vbat*).  This could damage the real-time clock on the Teensy.  This was fixed by the revision B board that was released in August 31 2016.

### Teensy LC and Feather adapter compatibility ###
- The Teensy LC board is the same size as the Teensy 3.2:
- The DAC (digital to analog converter) pin is in the same place as the Teensy 3.2, though on the Teensy LC, it is *A12* instead of *A14*.
- The Teensy LC does not have a *Vbat* connection to power a real time clock.  Instead the pin is used to convert the signal of pin 17 (*A3*) from 3.3v to the *VIN* voltage level, and it is useful for using it on *WS2812B* (*neopixel*) lights.  You don't have to connect the pin, but nothing on the feather adapter uses it. 

### Teensy 3.5/3.6 and Feather adapter compatability ###
- The Teensy 3.5 and 3.6 are longer than the 3.1/3.2 boards, and the interior 5 pins (*Reset*, *Program*, *3.3*, *ground*, and *Vbat* are in a different location).
- This means you need to mount the Teensy either under the feather adapter or up taller so the board is over the LIPO charger at the back of the feather.
- You will need to use a wire to connect A21 (the first DAC) to the pin where the A14 is on the feather adapter (between the *Program* pin and pin 13).
- You will also need a wire to connect the *Program* pin and where it is on the Teensy 3.2.
- Instead of the *Program* pin, you could connect the *Reset* pin instead.
- The *Vbat* and rear *3.3v* and *ground* pins do not need to be connected.

### Teensy 4.0 and Feather adapter compatability ###
- The Teensy 4.0 is the same shape as the Teensy 3.2, but there are a few differences.
- The Teensy 4.0 only has the *VUSB* pin as an interior pin.  It doesn't have *AREF*, *A10*, and *A11*.
- The feather adapter does not bring out *A10* and *A11*, so you don't need to connect them.
- The feather adapter does bring out *AREF*.  The Teensy 4.0 does not have an adjustable analog reference voltage, so you should connect *3.3v* to the *AREF* pin in the feather adapter.
- The Teensy 4.0 does not have a DAC (digital to analog converter) that can be used to play mono sounds.  This means you cannot use mono sound produced by feather wings like the *prop maker*.
- The *on/off* pin on the Teensy 4.0 is where the DAC pin (A14) is located on the Teensy 3.1/3.2.  You will need to verify that any feather wings you use do not use this pin.  Or you could just not attach the pin to the feather adapter.

### Teensy 4.1 and Feather adapter compatability ###
- The Teensy 4.1 has the same issues as the Teensy 4.0 (no AREF pin, no DAC, etc.);
- Because it is longer than the Teensy 4.0/3.2/LC, it has the same issues as the Teensy 3.5/3.6 in that if you want the Program pin connected, you will need to run a wire to connect it from the Teensy 4.1 to the Feather adapter;
- You will also need to mount the Teensy either under the feather adapter or up taller so the board is over the LIPO charger at the back of the feather adapter. 

## Power relays
- [Adafruit: Feather power relay](https://www.adafruit.com/product/3191)
- [Adafruit: Latching mini power relay](https://www.adafruit.com/product/2923)
- [Adafruit: Non-latching mini power relay](https://www.adafruit.com/product/2895)

## Prototype boards
- [Adafruit: Single prototype board](https://www.adafruit.com/product/2884)
- [Adafruit: Double prototype board](https://www.adafruit.com/product/2890)
- [Adafruit: Triple prototype board](https://www.adafruit.com/product/3417)
- [Adafruit: Quad 2x2 prototype board](https://www.adafruit.com/product/4253)
- [Adafruit: Quad side-by-side prototype board](https://www.adafruit.com/product/4254)
- [Adafruit: Terminal block](https://www.adafruit.com/product/2926)
- [Particle: Triple prototype board](https://store.particle.io/products/particle-featherwing-tripler)

## Header kits
- [Adafruit: Normal female feather header kit](https://www.adafruit.com/product/2886)
- [Adafruit: Short female feather header kit](https://www.adafruit.com/product/2940)
- [Adafruit: Short male feather header kit](https://www.adafruit.com/product/3002)
- [Adafruit: Stacking feather headers](https://www.adafruit.com/product/2830)
- [Sparkfun: Stacking feather headers](https://www.sparkfun.com/products/15187)

## Displays
- Adafruit TFT color displays
- - [Adafruit: TFT 2.4" 320x240 display + touchscreen](https://www.adafruit.com/product/3315)
- - [Adafruit: TFT 3.5" 480x320 display + touchscreen](https://www.adafruit.com/product/3651)
- - [Adafruit: Mini TFT color display with joystick](https://www.adafruit.com/product/3321)
- Adafruit OLED mono displays
- - [Adafruit: OLED 128x32](https://www.adafruit.com/product/2900)
- Adafruit e-ink displays
- - [Adafruit: Tri-color 2.13" 212x104 e-ink display](https://www.adafruit.com/product/4128)
- - [Adafruit: Mono 2.13" 250x122 e-ink display](https://www.adafruit.com/product/4195)
- Adafruit LED matrix displays
- - [Adafruit: 15x7 CharliePlex display](https://www.adafruit.com/product/2965)
- - [Adafruit: 4x8 Neopixel, i.e. WS2812B LEDs](https://www.adafruit.com/product/2945)
- - [Adafruit: 6x12 Dotstar, i.e. Apa102 LEDs](https://www.adafruit.com/product/3449)
- - [Adafruit: 8x16 LED matrix display](https://www.adafruit.com/product/3149)
- Adafruit character segment displays
- - [Adafruit: 0.54" quad alphanumeric 14-segment display](https://www.adafruit.com/product/3127)
- - [Adafruit: 0.56" 4 digit 7-segment display](https://www.adafruit.com/product/3106)
- Adafruit specialized displays
- - [Adafruit: AMG8833 IR Thermal Camera](https://www.adafruit.com/product/3622)

## Motors
- [Adafruit: DC motor + stepper](https://www.adafruit.com/product/2927)
- [Adafruit: 8-channel PWM or Servo](https://www.adafruit.com/product/2928)

## Communication
- [Adafruit: Feather ethernet](https://www.adafruit.com/product/3201)
- [Particle: Feather ethernet](https://store.particle.io/products/particle-ethernet-featherwing), based on the WIZnet W5500 chip
- [Adafruit: Arilift wifi via ESP32](https://www.adafruit.com/product/4264)
- Adafruit: RFM95W (LoRa capable radio)
- - [Adafruit: RFM95W 900 MHz](https://www.adafruit.com/product/3231), 868 or 915 MHz for use in Americas ITU 2 license-free ISM, or for amateur use with restrictions.
- - [Adafruit: RFM95W 433 MHz](https://www.adafruit.com/product/3232), 433 MHz for use in Europe ITU 1 license-free ISM, or for amateur use with restrictions.
- Adafruit: RFM69HCW (basic packetized FSK/GFSK/MSK/GMSK/OOK radio)
- - [Adafruit: RFM69HCW 900MHz](https://www.adafruit.com/product/3229), 868 or 915 MHz for use in Americas ITU 2 license-free ISM, or for amateur use with restrictions.
- - [Adafruit: RFM69HCW 433Mhz](https://www.adafruit.com/product/3230), 433 MHz for use in Europe ITU 1 license-free ISM, or for amateur use with restrictions.

## Miscellaneous
- [Adafruit: GPS](https://www.adafruit.com/product/3133)
- [Adafruit: Power monitoring](https://www.adafruit.com/product/3650)
- [Adafruit: Music maker](https://www.adafruit.com/product/3357)
- [Adafruit: Music maker with amp](https://www.adafruit.com/product/3436)
- [Adafruit: ADXL343 + ADT7410 Sensor](https://www.adafruit.com/product/4147)
- [Adafruit: Joystick + 5 buttons](https://www.adafruit.com/product/3632)
- [Adafruit: Prop maker](https://www.adafruit.com/product/3988)

## Sparkfun
- [Sparkfun: Feather to Qwiic I2C](https://www.sparkfun.com/products/16138)

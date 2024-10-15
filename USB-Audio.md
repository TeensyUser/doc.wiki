Teensy appears as a USB sound device.
* Arduino's Tools > USB Type menu must be set to Audio
* USB input & output does not cause the Teensy Audio Library to update. ~~At least one non-USB input or output object must be present for the entire library to update~~. As from Teensyduino 1.58 this restriction no longer applies.


![](https://www.pjrc.com/teensy/gui/img/usbtype_audio.png)
![](https://www.pjrc.com/teensy/gui/img/usbtype_audio_out.png)

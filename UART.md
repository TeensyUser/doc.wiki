# UART : Universal asynchronous receiver transmitter

## Links
* [UART](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver-transmitter): Universal asynchronous receiver transmitter
* [Arduino Serial](https://www.arduino.cc/reference/en/language/functions/communication/serial/)
* [Teensy Serial](https://www.pjrc.com/teensy/td_serial.html) :: PJRC Teensy notes

## Information
* **On ARM Teensy the UARTs are 3.3V**.  Note, Teensy LC, 3.6, and 4.0 can be damaged if they are attached to a 5v system via a UART.

* Physical connection requires RX and Tx and GND between two similar devices - and Tx on each end connects to Rx on the other end.

* Both devices must establish common connection parameters. This includes baud rate, parity setting, # of data bits and number of stop bits.

* On Teensy different models have different number of Serial# ports:
These are used as Serial1 or Serial2 [ ... ] denoted on the Teensy Card as TX1/RX1 or TX2/RX2 [ ... ]

* TBD: There are differences across the Teensy's with regard to FIFO support. T_4.x has FIFO on all ports, T_3.x on #1 and #2.  These FIFO's allow effective speeds of 2 or 3 M baud

* Teensy 3.1, 3.2, 3.5, and 3.6 have hardware flow control using *CTS* and *RTS* on some serial ports.  The *RTS* pin can be any pin, the *CTS* pin is fixed based on the serial port.  The Teensy LC and 4.0 do not have hardware support for *CTS*.

* Features and functions are supported according to the [Arduino Serial](https://www.arduino.cc/reference/en/language/functions/communication/serial/) and [Teensy Serial](https://github.com/TeensyUser/doc/wiki/UART-:-Universal-asynchronous-receiver-transmitter) links.

* On Teensy Serial is USB Serial - using native USB hardware and does not share any pins with Serial1 like some Arduino devices.

## Details
* Teensy LC: 3 serial ports, no serial ports have FIFOs
* Teensy 3.1 & 3.2: 3 serial ports, Serial1 & Serial2 have 8 byte FIFOs
* Teensy 3.5 & 3.6: 6 serial ports, Serial1 & Serial2 have 8 byte FIFOs
* Teensy 4.0: 7 serial ports, all serial ports have 4 byte FIFOs
* Teensy LC, 3.1, 3.2, 3.5, and 3.6 have the first 3 serial ports on the same pins (Serial1 = 0/1, Serial2 = 9/10, Serial3 = 7/8).
* Teensy 4.0 only has one serial port (Serial1) in the same location as the other Teensys.  Teensy 4.0 Serial2 (pins 7/8) is in the same location as the other Teensys Serial3.  The other serial ports are on different pins.  

## Sample Teensy sketch
Sample Teensy sketch to feed UART Serial1 or Serial2 out USB Serial for use like an FTDI converter:
```cpp
#define LOOP_BAUD   115200

void setup() {
	Serial.begin(115200);
	while (!Serial && millis() < 4000 );
	pinMode( LED_BUILTIN, OUTPUT );
	digitalWrite(LED_BUILTIN, 1);
	Serial.println("\n" __FILE__ " " __DATE__ " " __TIME__);
	Serial1.begin( LOOP_BAUD );
	Serial2.begin( LOOP_BAUD );
	Serial.print("\n Serial 1 or 2 USE BAUD::");
	Serial.println(LOOP_BAUD);
}

char rdBuff[1025];
void loop() {
	if ( Serial.available() ) {
		int ii;
		someBlink();
		while ( (ii = Serial.available()) ) {
			if ( ii > 1024 )ii = 1024;
			Serial.readBytes( rdBuff, ii);
			rdBuff[ii] = 0;
			Serial.write( rdBuff, ii );
		}
	}
	if ( Serial1.available() ) {
		int ii;
		someBlink();
		while ( (ii = Serial1.available()) ) {
			if ( ii > 1024 )ii = 1024;
			Serial1.readBytes( rdBuff, ii);
			rdBuff[ii] = 0;
			Serial.write( rdBuff, ii );
		}
	}
	if ( Serial2.available() ) {
		int ii;
		someBlink();
		while ( (ii = Serial2.available()) ) {
			if ( ii > 1024 )ii = 1024;
			Serial2.readBytes( rdBuff, ii);
			rdBuff[ii] = 0;
			Serial.write( rdBuff, ii );
		}
	}

}

uint32_t LastB = 0;
void someBlink() {
	if ( millis() - LastB > 100) {
		LastB = millis();
		digitalWrite(LED_BUILTIN, !digitalRead(LED_BUILTIN));
	}
}

```

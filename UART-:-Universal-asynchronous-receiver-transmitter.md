*** [UART](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver-transmitter)
*** [Arduino Serial](https://www.arduino.cc/reference/en/language/functions/communication/serial/)

### On ARM Teensy the UARTs are 3.3V 

*** Physical connection requires RX and Tx and GND between two similar devices - and Tx on each end connects to Rx on the other end.

*** Both devices must establish common connection parameters. This includes baud rate, parity setting, # of data bits and number of stop bits.

*** On Teensy different models have different number of Serial# ports:
These are used as Serial1 or Serial2 [ ... ] denoted on the Teensy Card as TX1/RX1 or TX2/RX2 [ ... ]

Features and functions are supported according to the [Arduino Serial](https://www.arduino.cc/reference/en/language/functions/communication/serial/) link.

On Teensy Serial is USB Serial - using native USB hardware and does not share any pins with Serial1 like some Arduino devices.
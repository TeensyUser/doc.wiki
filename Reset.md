All 3.x and 4.x Teensies can do a reset in software:

```
SCB_AIRCR = 0x05FA0004;
```

Similar to reset, but starts the bootlader:

```
asm volatile ("BKPT 254");
```

For using the Power-Pin on the Teensy 4 you can use this library:

[https://github.com/TeensyUser/doc/wiki/Teensy-Libraries#teensy-4041-power-button-support](https://github.com/TeensyUser/doc/wiki/Teensy-Libraries#teensy-4041-power-button-support)
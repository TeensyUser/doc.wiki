All 3.x and 4.x Teensy can do a reset via software:

```
SCB_AIRCR = 0x05FA0004;
```
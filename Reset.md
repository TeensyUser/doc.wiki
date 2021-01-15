All 3.x and 4.x Teensies can do a reset in software:

```
SCB_AIRCR = 0x05FA0004;
```

Similar to reset, but starts thr bootlader:

```
asm volatile ("BKPT 254");
```
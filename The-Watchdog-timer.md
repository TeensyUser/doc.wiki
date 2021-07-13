This library exists to show use of Teensy 4.x watchdog timers with examples:
[Teensy 4 Watchdog library](https://github.com/tonton81/WDT_T4/)

This PJRC Forum post [https://forum.pjrc.com/threads/67649-Non-volatile-data-for-debugging-RTWDOG-reset?p=282962&viewfull=1#post282962](Non-volatile-data-for-debugging-RTWDOG)

Shows another manually created WDOG created on Teensy 4.x and also notes how the persistent ( while powered ) nature of the RAM2/DMAMEM can retain data values in use before the watchdog restart can be present on restart after the watchdog time out.

***

```cpp
DMAMEM byte myWarmRam[13]; // This array will be in RAM2 and present with prior values on restart.
```

When allocated this way it will reside at a specific location between restarts, and this memory is not zero initialized or otherwise overwritten - unless new code upload has it moved during the build.

***

```cpp
arm_dcache_flush(myWarmRam, sizeof(myWarmRam)); // In the watchdog expired restart code having the cache flushed to physical RAM
```

If the code restarts without the cache flushed, RAM won't hold the most recent values.


A working example of this posted here : [watchdog3_demo.ino  with DMA Storage and recall](https://forum.pjrc.com/threads/67649-Non-volatile-data-for-debugging-RTWDOG-reset?p=283532&viewfull=1#post283532)


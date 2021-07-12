This library exists to show use of Teensy 4.x watchdog timers with examples:
[https://github.com/tonton81/WDT_T4/](Teensy 4 Watchdog library)

This PJRC Forum post [https://forum.pjrc.com/threads/67649-Non-volatile-data-for-debugging-RTWDOG-reset?p=282962&viewfull=1#post282962](Non-volatile-data-for-debugging-RTWDOG)

Shows another manually created WDOG created on Teensy 4.x and also notes how the persistent ( while powered ) nature of the RAM2/DMAMEM can retain data values in use before the watchdog restart can be present on restart after the watchdog time out.

***

`DMAMEM byte myWarmRam[13]; // This array will be in RAM2 and present with prior values on restart.`

When allocated this way it will reside at a specific location between restarts, and this memory is not zero initialized or otherwise overwritten - unless new code upload has it moved during the build.

***

`// In the watchdog expired restart code having the cache flushed to physical RAM requires`
`arm_dcache_flush(myWarmRam, sizeof(myWarmRam));`

If the code restarts without the cache flushed, RAM won't hold the most recent values.



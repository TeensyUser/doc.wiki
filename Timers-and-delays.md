# This currently is WIP (luni)

## Delaying

delay(), delayMicrosecons(), delayNanoseconds
...

## Delay without blocking
* using millis() micros()...
* using elapsedMillis() elapsedMicroseconds()
* using the cycle counter
  * extend to 64bit
  * using the RTC interrupt to maintain the 64bit cycle counter
## Using Timers
* IntervalTimer
* TeensyTimerTool

## Using the RTC

## Using the std::chrono functionality


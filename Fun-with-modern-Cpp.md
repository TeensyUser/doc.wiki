<a name="start"></a> Here a few things from the more modern corners of c++ which can be useful in embedded applications.

- [**Initializer Lists**]()
  - [Initializing arrays of class objects](#initializing-arrays-of-class-objects)
  - [Using initializer lists](#using-initializer-lists)
- [**Callbacks**]()
  - [Tricks for legacy callbacks](callbacks#tricks-for-legacy-callbacks)
  - [Using modern callback concepts](callbacks#using-modern-callback-concepts)
- [**Durations, Clocks and Time Points (std::chrono)**]()
    - [**Concepts**](durations-timepoints-and-clocks#concepts)
      - [Durations](durations-timepoints-and-clocks#durations)
      - [Time points and clocks](durations-timepoints-and-clocks#time-points-and-clocks)
    - [**Implementing a high precision Teensy clock** (TBD)]()
        - [Extending ARM_DWCCNT to 64bit]()
        - [Using the periodic timer of the RTC]()
        - [Defining teensy_clock]()
        - [Usage examples]()

-----
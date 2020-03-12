The usual way to provide a callback mechanism in embedded programming is to store the address of a user supplied callback function in a variable. If you want to invoke the callback you would simply call it through the stored pointer. While this works of course, it has some nasty drawbacks. The most annoying is, that you can not easily use a member function as a callback. 

This tutorial demonstrates how to use `std::function<>` to implement a callback mechanism without the limitations of a plain function pointer. 

## A Simple Timer Class

In the course of this tutorial we will use the following simple software timer as an example of a class providing a callback mechanism. 

Here the class declaration (goes into ```SimpleTimer.h```)
```c++
#pragma once
#include "Arduino.h"

using callback_t = void (*)(void);   // c++ way to define a function pointer (since c++11)
//typedef void (*callback_t)(void);  // traditional C typedef way works as well

class SimpleTimer
{
 public:
    void begin(unsigned period, callback_t callback);
    void tick(); // call this as often as possible

 protected:
    unsigned period;
    elapsedMicros timer;
    callback_t callback;
};
``` 
Class definition (goes into ```SimpleTimer.cpp```)
```c++
#include "SimpleTimer.h"

void SimpleTimer::begin(unsigned _period, callback_t _callback)
{
    period = _period;
    callback = _callback;
    timer = 0;
}

void SimpleTimer::tick()
{
    if (timer >= period)
    {
        timer -= period;
        callback();
    }
}
```

How does it work? 
- The ```begin``` function takes and stores the timer period and the callback function and resets the elapsedMicros based timer variable. 

- The `tick()` function does the actual timing. You should call it as often as possible. It simply checks if the elapsed time is larger than the timer period and, in this case, invokes the callback function and resets the timer variable. 


You use the timer class as shown below. Here we define the callback function ```onTimer()``` and attach it to the timer which will call it every 100ms. 

```c++
#include "SimpleTimer.h"

SimpleTimer timer;

void setup()
{
    timer.begin(100'000, onTimer);
}

void loop()
{
    timer.tick(); // update
}

void onTimer()    // callback Function
{
    Serial.printf("Called at %d ms\n", millis());
}
```
Which will print out:
```
Called at 500 ms
Called at 600 ms
Called at 700 ms
Called at 800 ms
Called at 900 ms
...
```

## A Frequency Generator

Now, let's use our SimpleTimer class to implement a frequency generator. Of course the timer, which will generate the output signal, can be regarded as implementation detail. Thus, we try to hide it away from the user and encapsulate it in the frequency generator class. 

Here the declaration (goes into FrequencyGenerator.h)
```c++
#pragma once
#include "SimpleTimer.h"

class FrequencyGenerator
{
 public:
    FrequencyGenerator(unsigned pin);

    void setFrequency(float Hz);

 protected:
    SimpleTimer timer;
    unsigned pin; 

    void onTimer();
};
```

and the definition (goes into FrequencyGenerator.cpp)

```c++
#include "FrequencyGenerator.h"

FrequencyGenerator::FrequencyGenerator(unsigned _pin)
{
    pin = _pin; 
    pinMode(pin, OUTPUT);
}

void FrequencyGenerator::setFrequency(float frequency)
{
    unsigned period = 0.5f * 1E6f / frequency;
    timer.begin(period, onTimer);
}

void FrequencyGenerator::onTimer()
{
    digitalWriteFast(pin, !digitalReadFast(pin));
}
```
The idea is to define a member function `onTimer()` which simply toggles the output pin and 
attach this function as callback to the timer in `setFrequency(float)`. 

Unfortunately, the compiler doesn't like our smart idea at all and complains that we try to pass the address of a non-static member function to `timer.begin`, which expects an address of a simple void function. 

```
src/FrequencyGenerator.cpp: In member function 'void FrequencyGenerator::setFrequency(float)':
src/FrequencyGenerator.cpp:12:32: error: invalid use of non-static member function
     timer.begin(period, onTimer);    
                                ^
```



Work in progress...
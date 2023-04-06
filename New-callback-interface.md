# UNDER CONSTRUCTION

## Introduction
Teensyduino, starting from version 1.59, has replaced the traditional function pointer interface for attaching callbacks with a more modern interface using the `inplace_function` facility.
`inplace_function` is a version of the std::function type that is designed to work without dynamic memory allocation. It allows you to create a function object that can store pretty much any callable object in a statically allocated buffer, rather than allocating memory on the heap. 

Callable objects include e.g.
- Traditional callbacks, i.e. pointers to void functions
- Functors as callback objects
- Static and non static member functions
- Lambdas

## Why bother?
In the Arduino ecosystem callbacks are often required to be of type `void(*)()`. I.e., simple pointers to void functions. If, for example, you want to attach callbacks to pin interrupts you'd do something like:

```c++
void myCallback_0() {
    Serial.println("pin0");
}

void myCallback_1(){
    Serial.println("pin1");
}

void setup(){
    pinMode(0, INPUT_PULLUP);
    pinMode(1, INPUT_PULLUP);

    attachInterrupt(0, myCallback_0, FALLING);
    attachInterrupt(1, myCallback_1, FALLING);
}

void loop(){
}
```

While the code shown above works, it might get tedious if we need to attach a lot of interrupts. Would be good to have one callback which would get information about the pin passed in. However, since such a  callback requires the pin number as a parameter it is not compatible to the `void(*)()`   functions required by `attachInterrupt`. Thus, it can not be attached to the pin interrupt directly. We can of course work around this by defining some relay functions:

```c++
void myCallback(int pin) {  // callback which accepts a paramter
    Serial.printf("pin %d\n", pin);
}

void relay0(){
    myCallback(0);
}

void relay1(){
    myCallback(1);
}

void setup(){
    pinMode(0, INPUT_PULLUP);
    pinMode(1, INPUT_PULLUP);

    attachInterrupt(0, relay0, FALLING);
    attachInterrupt(1, relay1, FALLING);
}

void loop(){
}
```
Hm, not really better than the first one. But, we can improve by using anonymous functions (aka lambda expressions) and let the compiler do all the work for us:
```c++
void myCallback(int pin) {  // callback which accepts a paramter
    Serial.printf("pin %d\n", pin);
}

void setup(){
    pinMode(0, INPUT_PULLUP);
    pinMode(1, INPUT_PULLUP);

    attachInterrupt(0, [] { myCallback(0); }, FALLING);
    attachInterrupt(1, [] { myCallback(1); }, FALLING);
}

void loop(){
}
```

Basically, the lambda expression `[]{myCallback(0);}` tells the compiler to
- generate an anonymous function which takes no arguments
- use the expression between the braces as function body and
- return a pointer to this function.

Which is exactly what we did manually with our relay functions.

Here another example, showing how to blink an LED with an IntervalTimer (old function pointer interface) using a lambda expression.

```c++
IntervalTimer t1;  // assume old function pointer interface

void setup(){
    pinMode(LED_BUILTIN, OUTPUT);
    t1.begin([] { digitalToggleFast(LED_BUILTIN); }, 250'000);
}

void loop(){
}
```
Again, the lambda expression tells the compiler to generate a anonymous function with the simple digitalToggle body and to return a pointer to it. This pointer is passed to the begin function of the IntervalTimer and all is working nicely. 

Lets try something more 


## Using modern callback concepts

### A simple timer class as callback provider

We will use the following simple software timer as an example of how to develop a class providing a modern callback mechanism. Here the class declaration (the complete sketch can be found [here](https://github.com/TeensyUser/doc/tree/master/examples/Better-Callbacks)).

Let's start with the usual `void(*)()` type callback

```c++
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
and here the definition:
```c++
void SimpleTimer::begin(unsigned _period, callback_t _callback)
{
    period = _period;
    callback = _callback;
    timer = 0;
}

void SimpleTimer::tick()
{
    if (timer >= period){
        timer -= period;
        callback();
    }
}
```
**How does it work?**
- The ```begin``` function takes and stores the timer period and the callback function and resets the `elapsedMicros` based timer variable.
- The `tick()` function does the actual timing. You should call it as often as possible. It simply checks if the elapsed time is larger than the timer period and, in this case, invokes the callback function and resets the timer variable.

You can use the timer class as shown in the example below where we define the callback function `onTimer()` and attach it to the timer which will call it every 100ms.

```c++
SimpleTimer timer;

void setup(){
    timer.begin(100'000, onTimer);  // start timer and attach callback
}

void loop(){
    timer.tick();                   // update as often as possible
}

void onTimer(){                     // callback Function
    Serial.printf("Called at %d ms\n", millis());
}
```
Which will print out:
```
Called at 500 ms
Called at 600 ms
Called at 700 ms
...
```

[Back](#start) | [Fun with modern c++](fun-with-modern-cpp#start)

### Encapsulating the SimpleTimer

Now, let's use our `SimpleTimer` class to implement a frequency generator class. The fact that we use a SimpleTimer to generate the frequency can be considered an implementation detail. Thus, we would like to hide the `SimpleTimer` away from the user and encapsulate it in the frequency generator class instead. To achive this we define a member function `onTimer()` which simply toggles the output pin and try to attach this function as callback to the encapsulated `SimpleTimer`.

Here the declaration:
```c++
class FrequencyGenerator
{
 public:
    void begin(unsigned pin);
    void setFrequency(float Hz);

 protected:
    SimpleTimer timer;  // encapsulate the timer in the class
    unsigned pin;

    void onTimer();     // callback function
};
```

and here the corresponding definitions:

```c++
void FrequencyGenerator::begin(unsigned _pin)
{
    pin = _pin;
    pinMode(pin, OUTPUT);
}

void FrequencyGenerator::setFrequency(float frequency)
{
    unsigned period = 0.5f * 1E6f / frequency;
    timer.begin(period, onTimer); // attach callback
}

void FrequencyGenerator::onTimer()  // callback
{
    digitalWriteFast(pin, !digitalReadFast(pin));
}
```

Unfortunately, the compiler doesn't like our smart class at all and complains that we try to pass the address of a non-static member function to `timer.begin`, which expects an address of a void function returning void;

```
FrequencyGenerator.cpp: In member function 'void FrequencyGenerator::setFrequency(float)':
FrequencyGenerator.cpp:12:32: error: invalid use of non-static member function
     timer.begin(period, onTimer); // attach callback
                                ^
```

The root cause for this compiler error is, that all non static member functions carry an implicit and invisible, compiler generated parameter. This parameter is needed to identify the actual object the member function belongs to. Therefore, the real signature of the `onTimer()` function doesn't fit to the required type, i.e., void(*)(). We could of course fix this by making `onTimer()` static. But, this would make it impossible to use more than one `FrequencyGenerator` at the same time, since all objects would share the same static `onTimer()` callback.

[Back](#start) | [Fun with modern c++](fun-with-modern-cpp#start)

### Using std::function instead of plain function pointers

Opposed to a traditional function pointer, a std::function typed variable can hold pretty much any object which can be called using  paranthesis semantics. (If you are interested in more details there is a nice writeup on stackoverflow [Should I use std::function or a function pointer in C++?](https://stackoverflow.com/q/25848690/1842762))

So, let's improve our timer example by using a std::function<>. Actually, all we have to do is to change the callback_t type alias. Instead of defining it as a void(*)() function pointer we redefine it to a std::function<void()> type.

```c++
...
#include <functional>

using callback_t = std::function<void(void)>; // define the callback type as std::function<void()>
//using callback_t = void (*)(void);          // plain function pointer

class SimpleTimer
{
 public:
 ...
```
[Back](#start) | [Fun with modern c++](fun-with-modern-cpp#start)

... To be continued...







## <a name='TraditionalCallbacks'></a>Traditional Callbacks
As usual you can simply attach a pointer to a parameter less void function.
```c++
IntervalTimer t1;

void plainOldCallback()
{
  // do something
}

void setup()
{
    t1.begin(plainOldCallback, 1000);
}
```

## <a name='FunctorsasCallbackObjects'></a>Functors as Callback Objects
[Functors](https://stackoverflow.com/questions/356950/what-are-c-functors-and-their-uses) are classes with an overridden function call operator and can be used as callback objects. In this case the overridden *operator()* will be invoked as callback. The following example shows a functor which generates a pulse with adjustable pulse width.

Functors are an easy concept to understand when you have a need for callbacks with context. The context (in this case the pin number and the pulse width) is stored in the class and is usually set in the constructor of the class. The `operator()` performs the intended action using those parameters. 


```c++
class PulseGenerator
{
public:
    PulseGenerator(unsigned _pin, unsigned _pulseLength)
        : pin(_pin), pulseLength(_pulseLength)
    {
       pin         = _pin;
       pulseLength = _pulseLength;
    }

    inline void operator()()
    {
        digitalWriteFast(pin, HIGH);
        delayMicroseconds(pulseLength);
        digitalWriteFast(pin, LOW);
    }

protected:
    unsigned pin, pulseLength;
};

//==============================================================

IntervalTimer t1, t2;

void setup()
{
    pinMode(1, OUTPUT);
    pinMode(2, OUTPUT);

    t1.begin(PulseGenerator(1, 5), 100);  // 5µs pulses on pin 1 every 100µs
    t2.begin(PulseGenerator(2, 10), 50);  // 10µs pulses on pin 2 every 50µs
}

void loop(){
}
```

## <a name='LambdaExpressionsandCallbackswithContext'></a>Lambda Expressions and Callbacks with Context

These days, functors have fallen out of fashion a bit. Mostly because c++11 introduced lambda expressions, which can do the same thing with a more compact syntax. Using lambda expressions as callbacks allows for some interesting use cases. If you are not familiar with lambdas, here a nice write up from Sandor Dago http://sandordargo.com/blog/2018/12/19/c++-lambda-expressions. And here one from Vishal Chovatiya: https://dzone.com/articles/all-about-lambda-functions-in-cfrom-c11-to-c17

The syntax may look weird at a first glance but once you understand the parts all is quite logical.  Lets look at a simple example:

```[](){ code }``` 

This will instruct the compiler to generate an anonymous function 

In the simplest case a lambda expression is instructing the compiler to generate a anonymous function


```[ capture_list ]( argument_list ) -> return_type { code }``` 
Most often the compiler can deduce the return type so you can omitt the `-> return_type` statement. Also, for callbacks, the argument_list is seldom used and can stay empty. The section 


Let's start with a simple example:

```c++
IntervalTimer t1;

void setup()
{
    while(!Serial);

    t1.begin([] { Serial.printf("I'm called at %d ms\n", millis()); });

    Serial.printf("Triggered at  %d ms\n", millis());
    t1.trigger(100ms);
}

void loop(){}
```
Output:
```
Triggered at  384 ms
I'm called at 484 ms
```

The example shows that there is no need to create a dedicated callback function. You can directly define it as a lambda expression in the call to beginOneShot. That's nice, but not very exciting.

It gets more interesting when you need to pass context to a callback function:

```c++
#include "TeensyTimerTool.h"
using namespace TeensyTimerTool;

elapsedMillis stopwatch;
OneShotTimer t1, t2, t3;

void callbackWithContext(unsigned pin)
{
    int callTime = stopwatch;
    Serial.printf("Do something with pin %u (%u ms)\n", pin, callTime);
}

void setup()
{
    while(!Serial);

     t1.begin([] { callbackWithContext(1); });
     t2.begin([] { callbackWithContext(2); });
     t3.begin([] { callbackWithContext(3); });

     stopwatch = 0;

     t1.trigger(20ms);
     t2.trigger(5ms);
     t3.trigger(50ms);
}

void loop()
{
}
```
Output:
```
Do something with pin 2 (5 ms)
Do something with pin 1 (20 ms)
Do something with pin 3 (50 ms)
```
It would be quite tedious to achieve the same with traditional function pointer callbacks.

A interesting use of this pattern is to call non static member functions. To demonstrate this let's assume you want to write a class which is supposed to blink on a specific pin. It takes the pin number in the constructor and toggles the pin whenever you call its blink function.
```c++
class Blinker
{
 public:
    Blinker(unsigned _pin)
    {
        pin = _pin;
        pinMode(pin, OUTPUT);
    }

    void blink() const
    {
        digitalWriteFast(pin, !digitalReadFast(pin));
    }

    protected:
       unsigned pin;
};
```

Then, simply use a lambda expression to call the blink member functions from the lambda callback of a timer object.

```c++
#include "TeensyTimerTool.h"
using namespace TeensyTimerTool;

// copy Blinker class definition here or use separate .h file

PeriodicTimer t1, t2, t3;

Blinker b1(1);           // blinks on pin 1
Blinker b2(7);           // blinks on pin 7
Blinker b3(LED_BUILTIN); // blinks the built in LED

void setup()
{
    t1.begin([] { b1.blink(); }, 1'000);
    t2.begin([] { b2.blink(); }, 2'000);
    t3.begin([] { b3.blink(); }, 50'000);
}

void loop() {}
```

## <a name='HowtoEncapsulateaTimeranditsCallbackinaClass'></a>How to Encapsulate a Timer and its Callback in a Class

The Blinker class from the previous example can be improved further. Since the timers are only needed to call the blink functions it would be much more elegant to directly encapsulate them in the class. Then, the timers could be seen as an implementation detail of the Blinker class and don't need to be known outside the class at all. The same applies for the blinker function which can be hidden (protected / private) as well.

So, lets try to get rid of the globally defined timers and their initialization in setup().
First move the blink function to the protected part of the class and add the timer as a member variable. The interesting part happens in beginPeriodic().
 As callback to the timer we define a lambda expression which captures the *this* pointer and uses it to call our own blink() member function.

Here the complete code:

File *blinker.h*
```c++
#pragma once

class Blinker
{
 public:
    Blinker(unsigned _pin, unsigned _period) // add blink period to the constructor
    {
        pin = _pin;
        period = _period;
    }

    void begin()  // better not initalizie peripherals in constructors
    {
        pinMode(pin, OUTPUT);
        timer.begin([this] { this->blink(); }, period);
    }

 protected:
    void blink() const // this will be called by the timer
    {
        digitalWriteFast(pin, !digitalReadFast(pin));
    }

    unsigned pin, period;
    PeriodicTimer timer;
};
```

File *someSketch.ino*
```c++
#include "blinker.h"

Blinker b1(1, 1'000);            // blinks on pin 1, 1ms
Blinker b2(7, 2'000);            // blinks on pin 7, 2ms
Blinker b3(LED_BUILTIN, 50'000); // blinks the built in LED, 50ms

void setup()
{
    b1.begin();
    b2.begin();
    b3.begin();
}

void loop() {}
```

The new Blinker class has a very clean public interface. It completely encapsulates the timer and its callback which makes using the class much easier. The user code can simply define some Blinker objects and and doesn't need to know anything about timers, lambdas and other nerdy stuff.


<a name="start"></a>
- [**Tricks for legacy callbacks**](#tricks-for-legacy-callbacks)
  - [Passing constant information to callbacks](#passing-constant-information-to-callbacks)
- [**Using modern callback concepts**](#using-modern-callback-concepts)
  - [A simple timer class as callback provider](#a-simple-timer-class-as-callback-provider)
  - [Encapsulating the SimpleTimer](#encapsulating-the-simpletimer)

----

<a name="start"></a> Here a few things from the more modern corners of c++ which can be useful in embedded applications.

- [**Initializer Lists**](#initializer-lists)
  - [Initializing arrays of class objects](#initializing-arrays-of-class-objects)
  - [Using initializer lists](#using-initializer-lists)
- [**Callbacks**](#callbacks)
  - [Tricks for legacy callbacks](#tricks-for-legacy-callbacks)
  - [Using modern callback concepts](#using-modern-callback-concepts)

# Initializer Lists
## Initializing arrays of class objects

If you have a class with a default constructor (parameter less constructor) you can easily declare arrays of objects of this class. Here an example showing how to do this with Servos

```c++
#include "Servo.h"

Servo servos[5];         // array of 5 Servo objects

void setup()
{
   servos[0].attach(3);  // attach pins to the Servos
   servos[1].attach(7);
   //...
}
```

However, if the constructor of your class needs parameters you need to pass them as shown below for the Encoder class. The Encoder constructor requires two pin numbers for phase A and phase B respectively.

```c++
#include "Encoder.h"

Encoder encoders[]{{1,2}, {4,7}, {0,15}}; // constructs 3 encoders at pins (1,2), (4,7) and (0,15)
constexpr int nrOfEncoders = sizeof(encoders) / sizeof(encoders[0]);

void setup(){}

void loop()
{
    for (int i = 0; i < nrOfEncoders; i++)
    {
        Serial.println(encoders[i].read());
    }
    delay(200);
}

```
[Back](#start)

## Using initializer lists

Initializer lists can be useful if you need to do something for a list of arbitrary objects. The following example shows how to set the pinMode of a bunch of pins to output:

```c++
void setup()
{
    constexpr uint8_t pinA = 3, LED = 13, STP = 7;

    for(uint8_t pin : {pinA, LED, STP}) // for each pin in the initializer list
    {
        pinMode(pin, OUTPUT);
    }
}
```

You can also use initializer lists as parameters to functions. Let's define a enhancement for the pinMode function which takes a list of pins instead of only one.

```c++
void pinMode(std::initializer_list<uint8_t> pins, uint8_t mode){
    for(uint8_t pin : pins){
        pinMode(pin, mode);
    }
}

// usage:
void setup(){
    constexpr uint8_t pinA = 3, LED = 13, STP = 7;
    pinMode({pinA, LED, STP}, OUTPUT);
}
```

[Back](#start)

# Callbacks
## Tricks for legacy callbacks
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
[Back](#start)

### Passing constant information to callbacks

While the code shown above works, it might get tedious if we need to attach a lot of interrupts. Would be good to have one callback which would get information about the pin passed in. However, since such a  callback requires a the pin as a parameter it is not compatible to the `void(*)()` functions required by `attachInterrupt`. Thus, it can not be attached to the pin interrupt directly. We can of course work around this by defining some relay functions:

```c++
void myCallback(int pin) {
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
Hm, not really better than the first one. But, we can improve this pattern a lot by letting the compiler do all the work by using anonymous functions aka lambda expressions:

```c++
void myCallback(int pin) {
    Serial.print("pin");
    Serial.println(pin);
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

[Back](#start)

Here another example, showing how to blink an LED with an IntervalTimer using a lambda expression.

```c++
IntervalTimer t1;

void setup(){
    pinMode(LED_BUILTIN, OUTPUT);
    t1.begin([] { digitalToggleFast(LED_BUILTIN); }, 250'000);
}

void loop(){
}
```
In case you don't need to change or stop the timer later you can even dispose of the global reference to it by using:

```c++
void setup()
{
    pinMode(LED_BUILTIN, OUTPUT);
    (new IntervalTimer())->begin([] { digitalToggleFast(LED_BUILTIN); }, 250'000);
}

void loop(){
}
```
Which will construct the timer on the heap where it happily blinks the LED in the background forever.

[Back](#start)

## Using modern callback concepts

### A simple timer class as callback provider

We will use the following simple software timer as an example of a class providing modern callback mechanism. Here the class declaration (the complete sketch can be found [here](https://github.com/TeensyUser/doc/tree/master/examples/Better-Callbacks)). 
Let's start with the usual void(*)() type callback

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

...and here the corresponding definitions:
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
- The ```begin``` function takes and stores the timer period and the callback function and resets the elapsedMicros based timer variable.
- The `tick()` function does the actual timing. You should call it as often as possible. It simply checks if the elapsed time is larger than the timer period and, in this case, invokes the callback function and resets the timer variable.


You use the timer class as shown in the example below where we define the callback function `onTimer()` and attach it to the timer which will call it every 100ms.

```c++
SimpleTimer timer;

void setup(){
    timer.begin(100'000, onTimer);  // start timer and attach callback
}

void loop(){
    timer.tick();                   // update as often as possible
}

void onTimer()                      // callback Function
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

[Back](#start)

### <a name='AFrequencyGeneratorusingtheSimpleTimerClass'></a>A Frequency Generator using the SimpleTimer Class

Now, let's use our `SimpleTimer` class to implement a frequency generator. The fact that we use a SimpleTimer to generate the frequency can be considered an implementation detail. Thus, we would like to hide the `SimpleTimer` away from the user and encapsulate it in the frequency generator class instead. To achive this we define a member function `onTimer()` which simply toggles the output pin and try to attach this function as callback to the encapsulated `SimpleTimer`.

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


### Using std::function instead of function pointers

Opposed to a traditional function pointer, a std::function typed variable accepts pretty much any object which can be called. (If you are interested in more details there is a nice writeup on stackoverflow [Should I use std::function or a function pointer in C++?](https://stackoverflow.com/q/25848690/1842762))


Before implementing this scheme for the frequency generator class, we'll have a look at some
examples demonstrating what we can do with our new toy.

### <a name='Functors-AddContexttoCallbacks'></a>Functors -  Add Context to Callbacks

Functors are normal c++ classes with an overridden function call operator. Here a very simple example (the complete code can be downloaded [here](https://github.com/TeensyUser/doc/tree/master/examples/Better-Callbacks/03_Functors)):
```c++
class PulseGenerator
{
 public:
    PulseGenerator(unsigned _pin, unsigned _pulseLength)
        : pin(_pin), pulseLength(_pulseLength)
    {
        pinMode(pin, OUTPUT);
    }

    void operator()()
    {
        digitalWriteFast(pin, HIGH);
        delayMicroseconds(pulseLength);
        digitalWriteFast(pin, LOW);
    }

 protected:
    unsigned pin, pulseLength;
};
```

The PulseGenerator constructor just stores the passed in pin number and pulse length. The actual pulse generation is done in the overloaded operator(). Since `std::function<>` variables accept functors we can, without any change in the SimpleTimer class, use a PulseGenerator object as callback. Whenever the timer invokes its callback the overloaded operator() of the pulse generator will called.


```c++
SimpleTimer timer;

void setup()
{
    timer.begin(10'000, PulseGenerator(0,2000)); // use a functor as callback and call it every 10ms
}

void loop()
{
    timer.tick();
}
```

As expected, this sketch produces a train of 2ms pulses with 10ms period.


![image](https://user-images.githubusercontent.com/12611497/76687973-fe561200-6628-11ea-9333-295507bf4e4b.png)

That's nice, but we can do even better.

TBD

### <a name='LambdaExpressionsandEncapsulation'></a>Lambda Expressions and Encapsulation
TBD

## <a name='AsimpleFunctionGeneratorClass'></a>A simple FunctionGenerator Class

WIP WIP WIP

So, let's improve our timer example by using a std::function<>. Actually, all we have to do is to exchange the type of the callback_t alias at the top of SimpleTimer.h from a function pointer to a `std::function<>`:


```c++
...
#include <functional>

using callback_t = std::function<void(void)>; // define a "void foo(void)" typed std::function
//using callback_t = void (*)(void);          // function pointer

class SimpleTimer
{
 public:
 ...
```


![image](https://user-images.githubusercontent.com/12611497/76678531-169e4080-65d9-11ea-970e-a7e63e53e3d2.png)







... To be continued...




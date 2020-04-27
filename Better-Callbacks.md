This tutorial shows some alternatives to the traditional pattern to implement a callback mechanism by function pointers. 
It ended up being a bit long but using modern c++ is so much fun that it might be worth following through anyway :-). Complete and compiling examples can be downloaded from the [GitHub repo](https://github.com/TeensyUser/doc/tree/master/examples/Better-Callbacks)

**Contents**

<!-- vscode-markdown-toc -->
* [Traditional Callbacks](#TraditionalCallbacks)
   * [Fun with existing libraries](#FunWithExistingLibraries)    
   * [Simple Timer Class as Callback Provider](#SimpleTimerClassasCallbackProvider)
   * [A Frequency Generator using the SimpleTimer Class](#AFrequencyGeneratorusingtheSimpleTimerClass)
* [Using std::function instead of function pointers](#Usingstd::functioninsteadoffunctionpointers)
	* [Functors -  Add Context to Callbacks](#Functors-AddContexttoCallbacks)
	* [Lambda Expressions and Encapsulation](#LambdaExpressionsandEncapsulation)
* [A simple FunctionGenerator Class](#AsimpleFunctionGeneratorClass)

<!-- vscode-markdown-toc-config
	numbering=false
	autoSave=true
	/vscode-markdown-toc-config -->
<!-- /vscode-markdown-toc -->

## <a name='TraditionalCallbacks'></a>Traditional Callbacks
The traditional way to provide a callback mechanism is to store the address of a user supplied callback function in a member variable of the callback provider. The provider can then invoke the callback by simply calling it using its stored address. 
```c++
using callback_t = void (*)(void); // c++11 version of  typedef void(*callback_t)() 

class Provider
{
public:
  Provider(callback_t cb)
  {
    callback = cb;  // store the address of the passed in function
  }

  void doSomething()
  {
    // some code which determines if the invocation of the callback is necessary
    // ...
    if(needed)
    {
      callback();  // invoke the callback through its stored address.
    }
  }

protected:
  callback_t callback;
  bool needed = false;
};
```  
Using the Provider class requires to pass the address of a valid callback function in the constructor: 
```c++
void myCallback()
{
  Serial.println("called");
}

Provider provider(myCallback);
//....
```


While this of course works, it has some nasty drawbacks. E.g., passing context, or using a member function as a callback can only be achieved by some ugly workarounds.

### <a name='FunWithExistingLibraries'></a>Fun with existing libraries

To be done...

### <a name='SimpleTimerClassasCallbackProvider'></a>Simple Timer Class as Callback Provider

In the course of this tutorial we will use the following simple software timer as an example of a class providing a callback mechanism. Here the class declaration (the complete sketch can be found [here](https://github.com/TeensyUser/doc/tree/master/examples/Better-Callbacks)):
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

...and here the corresponding definition:
```c++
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

### <a name='AFrequencyGeneratorusingtheSimpleTimerClass'></a>A Frequency Generator using the SimpleTimer Class

Now, let's use our SimpleTimer class to implement a frequency generator. The fact that we use a SimpleTimer to generate the frequency can be considered an implementation detail. Thus, we should try to hide the SimpleTimer away from the user and encapsulate it in the frequency generator class instead.

Here the declaration:
```c++
class FrequencyGenerator
{
 public:
    FrequencyGenerator(unsigned pin);

    void setFrequency(float Hz);

 protected:
    SimpleTimer timer;  // encapsulate the timer
    unsigned pin;

    void onTimer();     // callback function
};
```

and here the definition:

```c++
FrequencyGenerator::FrequencyGenerator(unsigned _pin)
{
    pin = _pin;
    pinMode(pin, OUTPUT);
}

void FrequencyGenerator::setFrequency(float frequency)
{
    unsigned period = 0.5f * 1E6f / frequency;
    timer.begin(period, onTimer); // attach callback
}

void FrequencyGenerator::onTimer()
{
    digitalWriteFast(pin, !digitalReadFast(pin));
}
```
The design idea is to define a member function `onTimer()` which simply toggles the output pin and then attach this function as  callback to the encapsulated timer.

Unfortunately, the compiler doesn't like our smart idea at all and complains that we try to pass the address of a non-static member function to `timer.begin`, which expects an address of a void function returning void;

```
FrequencyGenerator.cpp: In member function 'void FrequencyGenerator::setFrequency(float)':
FrequencyGenerator.cpp:12:32: error: invalid use of non-static member function
     timer.begin(period, onTimer); // attach callback
                                ^
```

The root cause for this compiler error is, that all non static member functions carry an implicit, invisible, compiler generated parameter which is needed to identify the actual object the member function belongs to. Thus, the real signature of the `onTimer` function doesn't fit to the required type (void function returning void). We could of course fix this by making ```onTimer()``` static. But, this would make it impossible to use more than one FrequencyGenerator at the same time, since all objects would share the same static `onTimer()` callback.


## <a name='Usingstd::functioninsteadoffunctionpointers'></a>Using std::function instead of function pointers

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




**Work in progress...**
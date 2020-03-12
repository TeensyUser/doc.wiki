The usual way to provide a callback mechanism in embedded programming is to store the address of a user supplied callback function in a variable. If you want to invoke the callback you would simply call it through the stored pointer. While this works of course, it has some nasty drawbacks. The most annoying is, that you can not easily attach a member function to a function pointer callback. 

This tutorial demonstrates how to use `std::function<>` to implement a modern c++ callback mechanism without the limitations of a plain function pointer. 

## A Simple Timer Class

In the course of this tutorial we will use the following simple software timer as an example of a class providing a callback mechanism. 

```c++
// Declaration  ==================================================================================

using callback_t = void (*)(void);   // c++ way to define a function pointer (since c++11)
//typedef void (*callback_t)(void);  // traditional C typedef way works as well

class SimpleTimer
{
 public:
    SimpleTimer(unsigned period, callback_t callback);
    void tick(); // call this as often as possible

 protected:
    unsigned period;    
    elapsedMicros timer;  
    callback_t callback;
};

// IMPLEMENTATION ==================================================================================

SimpleTimer::SimpleTimer(unsigned _period, callback_t _callback)
{
    period = _period;
    callback = _callback;    
    timer = 0;
}

void SimpleTimer::tick()
{
    if(timer >= period)
    {
      timer = 0; 
      callback();
    }
}
```

- The constructor takes and stores the timer period and a callback function and resets the elapsedMicros based timer variable. 

- The `tick()` function does the actual timing. You should call it as often as possible. It simply checks if the elapsed time is larger than the timer period and, in this case, invokes the callback function. 

### Usage

You can use the timer class as shown below, where we define and attach the callback function ```onTimer``` which will be called every 100ms. 
```c++
SimpleTimer timer(100'000, onTimer);

void setup()
{
}

void loop()
{
    timer.tick(); // update as often as possible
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

Work in progress...
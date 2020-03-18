## Teensy 3.x:
xxx
```c  
analogReadResolution(16);
  // for 10bit resolution
  //temperature = -1.8626 * analogRead(70) + 434.5;
  // for 16bit resolution
  temperature = -0.0293 * analogRead(70) + 440.5;
```

xxx
## Teensy 4:
The Teensy 4 core has an inbuilt function:

```c       
extern float tempmonGetTemp(void);

void setup() {
  while (!Serial);
}

void loop() {
  Serial.print( tempmonGetTemp() );
  Serial.println("°C");
  delay(500);
}
```

Note: Temperature conversion formula from degree Celsius to Fahrenheit is given by 

F = (C * 9.0f / 5.0f) + 32.0f
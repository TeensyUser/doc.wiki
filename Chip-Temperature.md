## Teensy 3.x:
TBD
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

![Circuit Image]()

The LED matrix, 7 push buttons, and piezo speaker are all wired to the Arduino Uno. The LED matrix connects to 8 digital pins (2-9) and 4 analog in pins (A0-A3) as described in [The LED Matrix: The Wiring](https://github.com/sunderrd/LED-Alarm-Clock/wiki/C.-The-LED-Matrix#the-wiring) and [LED Matrix: Connecting With Jumper Wires](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/connecting-with-jumper-wires).

![Schematic](https://github.com/sunderrd/LED-Alarm-Clock/blob/master/Images/Schematic.png)

     //--Pins
     #define CLK 8  // MUST be on PORTB! (Use pin 11 on Mega)
     #define LAT A3
     #define OE  9
     #define A   A0
     #define B   A1
     #define C   A2
     #define BUZZ 10

     #define UP_PIN      0
     #define LEFT_PIN    11
     #define DOWN_PIN    1
     #define RIGHT_PIN   13
     #define ALM_ON_PIN  A4
     #define MODE_PIN    12
     #define SNOOZE_PIN  A5

#### [NEXT PAGE: THE CLOCK](https://github.com/sunderrd/LED-Alarm-Clock/wiki/E.-The-Clock)
***Special note: All pages from this point on contain the added value of the project.***

![Circuit Image](https://github.com/sunderrd/LED-Alarm-Clock/blob/master/Images/Full_Circuit.png)

The LED matrix, 7 push buttons, and piezo speaker are all wired to the Arduino Uno. The LED matrix connects to 8 digital pins (2-9) and 4 analog in pins (A0-A3) as described in [The LED Matrix: The Wiring](https://github.com/sunderrd/LED-Alarm-Clock/wiki/C.-The-LED-Matrix#the-wiring) and [LED Matrix: Connecting With Jumper Wires](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/connecting-with-jumper-wires), with the following pin definitions:

     //--Pins
     #define CLK 8
     #define LAT A3
     #define OE  9
     #define A   A0
     #define B   A1
     #define C   A2

The push buttons are connected to the Arduino using five digital I/O pins (0-1 and 11-13) and the remaining analog input pins (A4-A5), since there are not enough digital input pins for all seven buttons. A specialized function was written to covert the analog input values to a digital value, as described in [The Buttons](https://github.com/sunderrd/LED-Alarm-Clock/wiki/F.-The-Buttons). The pins correspond to the buttons, according to the following definitions in the header:

    #define UP_PIN      0
    #define LEFT_PIN    11
    #define DOWN_PIN    1
    #define RIGHT_PIN   13
    #define ALM_ON_PIN  A4
    #define MODE_PIN    12
    #define SNOOZE_PIN  A5

The push buttons are connected to 5V at one terminal, and to the I/O pin, as well as to ground through a 10kΩ resistor at the other terminal. The resistor is included to act as a pull-down resistor to prevent incorrect reads of a `HIGH` value instead of `LOW` when the button is not pushed.

The piezo speaker is connected to pin 10 and uses the Arduino's built-in functionality to allow tones via PWM.

![Schematic](https://github.com/sunderrd/LED-Alarm-Clock/blob/master/Images/Schematic.png)  
*[Schematic including the push buttons and piezo speaker]*

**Note:** The above schematic only shows the push buttons and piezo speaker. All other analog input pins and digital I/O pins are connected to the ribbon cable that is attached to the LED matrix.

#### [NEXT PAGE: THE CLOCK](https://github.com/sunderrd/LED-Alarm-Clock/wiki/E.-The-Clock)
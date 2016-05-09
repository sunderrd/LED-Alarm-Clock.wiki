![Buttons](https://github.com/sunderrd/LED-Alarm-Clock/blob/master/Images/Buttons.JPG)  
*[The buttons used. White = Hour +/-. Green = Minute +/-. Blue = Mode Switch. Red = Snooze. Small black = Alarm on/off.]*

Since the LED matrix requires so many digital I/O pins to be operated, two of the buttons had to be relocated to two of the analog in pins on the Arduino. To handle the split of some buttons being read via digital input and others via analog input, the `read_button()` function was created as a universal button-reading function. For the two analog pins, a threshold was set, and any input voltage above that was read as a `HIGH` value.

    #define ANALOG_MAX 200

    //--Creates universal button read function
    //----for both analog and digital pins
    boolean read_button(int pin) {
      if (pin == ALM_ON_PIN || pin == SNOOZE_PIN) return (analogRead(pin) > ANALOG_MAX);
      else return digitalRead(pin);
    }

In addition, the push buttons being used are not debounced. Therefore a software debouncing is required for the project. To do this, the `debounce()` function was written. The function uses a `timer`, and waits until the button input value is high in addition to the timer returning a true value. The length of time, `DEBOUNCE_DELAY` is defined in the header as `50`. The `read_button()` function described above is also utilized by the `debounce()` function.

    boolean debounce(int pin) {
      boolean pressed = false;
      if (read_button(pin) && timer(DEBOUNCE_DELAY, &last_debounce_time)) {
        pressed = true;
      } else {
        pressed = false;
      }
      return pressed;
    }

The two functions created above create a more uniform and accurate reading of the button inputs; however, the pair return true values whenever the buttons are pressed, rather than a single time when the button is either pressed or released, as would be necessary by the alarm clock. To handle this, the `button_pressed()` function was created to return true only once when the button is released.

    //--Returns true once when button is released
    boolean button_pressed(int pin, boolean *button_on) {
      if (read_button(pin)) *button_on = true;
      if (*button_on && !read_button(pin)) {
        *button_on = false;
        return true;
      } else return false;
    }

The function uses a parameter, `*button_on` that is part of a global array of booleans, boolean `pressed_pointer[7]`, with each index corresponding to a different button. These indices are defined in the header as the following:

    //--Pointer array values
    #define UP_POINT      1
    #define LEFT_POINT    5
    #define DOWN_POINT    0
    #define RIGHT_POINT   6
    #define ALM_ON_POINT  4
    #define MODE_POINT    2
    #define SNOOZE_POINT  3

#### [NEXT PAGE: THE GRAPHICS](https://github.com/sunderrd/LED-Alarm-Clock/wiki/G.-The-Graphics)
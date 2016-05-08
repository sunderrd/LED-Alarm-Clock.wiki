Since the LED matrix requires so many digital I/O pins to be operated, two of the buttons had to be relocated to two of the analog in pins on the Arduino. To handle the split of some buttons being read via digital input and others via analog input, the `read_button()` function was created as a universal button-reading function. For the two analog pins, a threshold was set, and any input voltage above that was read as a `HIGH` value.

    #define ANALOG_MAX 200

    //--Allows for digital read of analog input pin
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



    //--Creates universal button read function
    //----for both analog and digital pins
    boolean button_pressed(int pin, boolean *button_on) {
      if (read_button(pin)) *button_on = true;
      if (*button_on && !read_button(pin)) {
        *button_on = false;
        return true;
      } else return false;
    }
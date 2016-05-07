The primary function to create the device's clock features, including time-keeping and timers, was the Arduino's `mills()` function.

### Timer
A timer function was written to allow timing of various elements in the device, without delaying progression of the other functions. The function provides an effective, but not the most efficient solution to creating a timer. Two parameters are passed to the function: `time_length` and `last_value`, which correspond to the length of time the timer will measure and a pointer that points to a global variable that stores the last time in which the timer reached its time limit. The function returns true when the current time, found via the `millis()` function, is greater than the last time at which the timer was "set off" by at least the given length of the timer.

    //--Returns true if time_length has passed since last true value returned
    boolean timer(int timer_length, unsigned long *last_value) {
      boolean out = false;
      unsigned long temp = millis();
      if (temp >= *last_value + timer_length) {
        *last_value = temp;
        out = true;
      }
      last_value = NULL;
      return out;
    }

This version of a timer function is not the most efficient, as it relies on having many global variables that correspond to the timer; however it is important to maintain the variable outside of the scope of the function in the case of the Arduino software, as it is looped repeatedly. A possible drawback to the timer, which was not applicable to this device but could apply to many other situations, lies in the need for a timer length that is less than the time the program takes to execute and return to the function via the loop. In such a case, the function would return true less frequently than the time length needed, and could cause timing issues on the device.
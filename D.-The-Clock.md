The primary function to create the device's clock features, including time-keeping and timers, was the Arduino's `mills()` function. To manage the storage of time values on the device, the struct `Time` was defined in the header file.

    //--Time struct; hours in 24 hr format
    typedef struct {
        int hour, minute, second, ms;
    } Time;

This struct is used to handle the values of two times: the current time (`clk`) and the time set for the alarm (`alrm`).

    //--Globals
    Time clk;
    Time alrm;

Using the `mills()` function, the clock is updated, based on the amount of time (in milliseconds) that have passed since the last time the clock values were updated. When the millisecond count (`clk.ms`) has reached a value of 1000, then the value of the second count is increased and the millisecond count is reset. Similarly, the minute count increases when the second count reaches 60, the hour count is increased when the minute count reaches 60, and the hour count is reset when the hour reaches 24 (representing a 24-hour clock).

    //--Updates time values of clk
    void update_time() {
      unsigned long temp = millis();
      clk.ms = temp - last_time;
      
      if (clk.ms >= 1000) {
        clk.second++;
        clk.ms -= 1000;
        last_time = temp;
      }
    
      if (clk.second >= 60) {
        clk.minute++;
        clk.second -= 60;
      }
    
      if (clk.minute >= 60) {
        clk.hour++;
        clk.minute -= 60;
      }
    
      if (clk.hour >= 24) {
        clk.hour -= 24;
      }
    }

The `update_time()` function is called every cycle of the main loop executed by the Arduino to keep the time up to date regularly.

### Timer
A timer function was written to allow timing of various elements in the device, without delaying progression of the other functions. The function provides an effective solution to creating a timer, albeit not the most efficient one. Two parameters are passed to the function: `time_length` and `last_value`, which correspond to the length of time the timer will measure and a pointer that points to a global variable that stores the last time in which the timer reached its time limit. The function returns true when the current time, found via the `millis()` function, is greater than the last time at which the timer was "set off" by at least the given length of the timer.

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

This version of a timer function is not the most efficient, as it relies on having many global variables that correspond to the timer; however, it is important to maintain the variable outside of the scope of the function in the case of the Arduino software, as it is looped repeatedly. A possible drawback to the timer, which was not applicable to this device but could apply to many other situations, lies in the need for a timer length that is less than the time the program takes to execute and return to the function via the loop. In such a case, the function would return true less frequently than the time length needed, and could cause timing issues on the device.

#### [NEXT PAGE: THE GRAPHICS](https://github.com/sunderrd/LED-Alarm-Clock/wiki/D.-The-Graphics)
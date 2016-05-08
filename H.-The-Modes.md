The clock is capable of switching through several different modes, roulette-style. To manage this, a global variable, `mode` is used to indicate which mode is currently being executed. The corresponding values of the `mode` variable and the different possible modes are defined in the header as follows:

    //--Modes
    #define CLASSIC     1
    #define PONG        4
    #define TIME_SET    5
    #define ALARM_SET   6
    #define ANALOG_PREP 2
    #define ANALOG      3

To switch between the various modes, the function `mode_select()` is utilized. This function sets the default start mode as the `TIME_SET` mode. It also uses the previously describe `button_pressed()` function to determine when the blue mode-switching button is pressed, and thereby move forward in the roulette by 1. When the `mode` value passes the final defined mode, it returns to the start of the roulette.

    //--Allows selection of mode via roulette
    void mode_select() {
      if (mode == 0) mode = TIME_SET;
      if (button_pressed(MODE_PIN, &pressed_pointer[MODE_POINT])) mode++;
  
      if (mode > 6 && mode != BONUS) mode = 1; //loops back to beginning of roulette
    }

After the current mode is determined, the mode must be executed. To do this, the `execute_mode()` function uses a switch statement to call the functions from the given modes, in addition to the `draw()` function when necessary (all modes except `ANALOG`). The function also handles the use of the `pong_background()` function, describe in [The Pong Game: Background Operation](https://github.com/sunderrd/LED-Alarm-Clock/wiki/I.-The-Pong-Game#background-operation).

    //--Executes given functions for each mode
    //--Calls display write function to modify y[]
    //--Draws new display
    void execute_mode() {
      if (mode != PONG) pong_background();
  
      switch (mode) {
      case CLASSIC:
        basic_digital(clk);
        draw();
        break;
      case PONG:
        pong_master();
        draw();
        break;
      case ALARM_SET:
        set_clk(&alrm);
        draw();
        break;
      case TIME_SET:
        set_clk(&clk);
        draw();
        break;
      case ANALOG_PREP:
        clear_display();
        mode = ANALOG;
        break;
      case ANALOG:
        draw_analog();
        break;
      default:
        mode = CLASSIC;
      }
  
      reset_display();
    }

The end of each loop resets the values in the drawing matrix via the `reset_display()` function in order to prevent ghosting.

### Digital

![Digital Clock](https://github.com/sunderrd/LED-Alarm-Clock/blob/master/Images/Digital-1.JPG)

The basic digital display is relatively simple. The color is set to red, and the numbers are written to the drawing matrix, in addition to two small squares, representing the colon seen in between the hour and minute numbers on digital clocks. To write the digits of the hours and minutes, the digits had to be separated from the two-digit values. Unlike many digital clocks, this clock will display a 0 in front of a single-digit hour value. It also displays the time in 24-hour format.

    //--Displays classic digital clock
    void basic_digital(Time disp_clock) {
      color = RED;
  
      write_num(disp_clock.hour/10, 0, 3, 2);
      write_num(disp_clock.hour%10, 7, 3, 2);
  
      filled_rect(15, 2, 5, 2);
      filled_rect(15, 2, 9, 2);
  
      write_num(disp_clock.minute/10, 19, 3, 2);
      write_num(disp_clock.minute%10, 26, 3, 2);
    }

The `basic_digital()` function also takes in the single parameter of a Time (clk or alrm) to be displayed. This allows the displaying of the main clock time on the `CLASSIC` and `TIME_SET` modes, as well as the alarm time on the `ALARM_SET` mode.

### Analog

![Analog Clock](https://github.com/sunderrd/LED-Alarm-Clock/blob/master/Images/Analog-1.JPG)

The analog clock mode is the only mode that does not utilize the drawing matrix, and rather uses the functions provided by Adafruit in the [GFX library](https://github.com/adafruit/Adafruit-GFX-Library). `matrix.drawCircle()` and `matrix.drawLine()` were the two library functions used to create the analog clock.

Because the `ANALOG` mode uses the GFX library without the drawing matrix, the previous frame must always be removed, to prevent ghosting. Unfortunately, clearing the screen upon every loop results in a rapid flashing of the screen. Therefore an `ANALOG_PREP` mode is used just before the `ANALOG` mode, that simply calls the `clear_screen()` function and then moves to the `ANALOG` mode. The `ANALOG` mode then uses the `draw_analog()` function to create the image on the screen.

    //--Draws image to screen
    //--Does not use y[] like other modes
    void draw_analog() {
      matrix.drawCircle(ANALOG_CENTER_X,7,7, PURPLE);
      boolean toRemove = timer(1000, &analog_last_second);
      write_hand(false, toRemove, AQUA);
      write_hand(true, toRemove, BLUE);
    }

A large part of this function is the use of the `write_hand()` function, which draws the hour and minute hands to the display. Since the hands do move while in this mode, unlike the surrounding circle, so they also must be removed when a new hand position is drawn. To do this, the variable `toRemove` is used, in part with a 1 second `timer`. This makes the hands remove the last hand and redraw the hand position every second.

    //--Draws hour and minute hands to screen
    void write_hand(boolean isHour, boolean toRemove, int hand_color) {
      int hand_x, hand_y;
      int hr = clk.hour;
      int mn = clk.minute;
      if (toRemove) {
        hr--;
        mn--;
        hand_color = BLACK;
      }
      if (isHour) {
        hand_x = ANALOG_CENTER_X + cos((hr/12.0)*(2.0*pi) - pi/2.0)*4;
        hand_y = ANALOG_CENTER_Y + sin((hr/12.0)*(2.0*pi) - pi/2.0)*4;
      } else {
        hand_x = ANALOG_CENTER_X + cos((mn/60.0)*(2.0*pi) - pi/2.0)*6;
        hand_y = ANALOG_CENTER_Y + sin((mn/60.0)*(2.0*pi) - pi/2.0)*6;
      }
      matrix.drawLine(ANALOG_CENTER_X, ANALOG_CENTER_Y, hand_x, hand_y, hand_color);
    }

The function calculates the endpoints of the hands by calculating the x and y distances from the center of the clock to the end of the hand, based on the angular value of the time relative to its maximum (min out of 60 and hour out of 12, * 2π).

### Time Set

The `set_clk()` uses the same display function as the `CLASSIC`, `basic_digital()`. The primary difference with the display of this mode lies in the flash of the clock. Each 0.9 seconds the digital clock will flash on or off, using a `timer`. To actually display the flash, the color is simply alternated from `RED` to `BLACK` and vis versa.

    //-Create flash
    if (timer(900, &last_time_flash)) flash_on = !flash_on;
    if (flash_on) color = RED;
    else color = BLACK;

Of course, the other major difference about the `TIME_SET` mode is that the time can be altered with the press of the buttons. Using the `button_pressed()` function, the hour and minute counts of the input clock are changed based on the given button that is pressed.

Each press of the buttons also resets the timer and sets the flash to be on, in order to allow the user to immediately see the changes to the time, rather than potentially waiting the short time for the flash to return the clock to a visible state.

    //-Makes changes with buttons
    if (button_pressed(UP_PIN, &pressed_pointer[UP_POINT])) {
      clk_set->hour++;
      last_time_flash = millis();
      flash_on = true;
    }
    if (button_pressed(DOWN_PIN, &pressed_pointer[DOWN_POINT])) {
      clk_set->hour--;
      last_time_flash = millis();
      flash_on = true;
    }
    if (button_pressed(RIGHT_PIN, &pressed_pointer[LEFT_POINT])) {
      clk_set->minute++;
      last_time_flash = millis();
      flash_on = true;
    }
    if (button_pressed(LEFT_PIN, &pressed_pointer[RIGHT_POINT])) {
      clk_set->minute--;
      last_time_flash = millis();
      flash_on = true;
    }

If the values of the input clock overstep their boundaries (0-59 for minutes, 0-23 for hours), then the value is looped back to the other end of the value's range.

    //-Cycles back when out of bounds
    if (clk_set->hour > HOUR_MAX) clk_set->hour = 0;
    if (clk_set->hour < 0) clk_set->hour = HOUR_MAX;
    if (clk_set->minute > MINUTE_MAX) clk_set->minute = 0;
    if (clk_set->minute < 0) clk_set->minute = MINUTE_MAX;

##### Alarm Set

The function used for the `TIME_SET` mode has a single parameter,  `*clk_set`, which allows the function to be used for either the clk or alrm times, with the same functionality.

    void set_clk(Time *clk_set)

Therefore, to execute the `ALARM_SET` mode, `set_clk(&alrm)` is called, rather than `set_clk(&clk)`.

#### [NEXT PAGE: THE PONG GAME](https://github.com/sunderrd/LED-Alarm-Clock/wiki/I.-The-Pong-Game)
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

After the current mode is determined, the mode must be executed. To do this, the `execute_mode()` function uses a switch statement to call the functions from the given modes, in addition to the `draw()` function when necessary (all modes except `ANALOG`). The function also handles the use of the `pong_background()` function, describe in [The Pong Game](https://github.com/sunderrd/LED-Alarm-Clock/wiki/F.-The-Pong-Game).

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

### Digital



### Analog



##### Analog Prep Mode



### Time Set



##### Alarm Set


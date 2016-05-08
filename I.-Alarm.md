The alarm is managed by repeatedly checking the status of the current time compared to the time that the alarm is set to occur at, as well as whether the alarm is turned on or off. Three main additional variables are used for the alarm:

    int clk_temp, alrm_temp;
    int snooze_time;

To control when/if the alarm needs to be sounded, the `check_alarm()` function is called each loop, in addition to the mode functions, `mode_select()` and `execute_mode()`, and time keeping function, `update_time()`. This function sets the status of `alarm_on`, switching it on or off when the alarm on/off button is pressed.

In addition, the variables mention above are used to determine a single-variable measurement of the alarm time, including appropriate snooze time. If the time matches the alarm time while the alarm is on, then the alarm is turned on through `alarm_sound()`.

Also, if the snooze button is pressed during this time, `snooze_time` is increased, thereby delaying the alarm for 9 minutes, as is standard on most alarm clocks.

    //--Controls when/if alarm should be set off
    void check_alarm() {

      if (button_pressed(ALM_ON_PIN, &pressed_pointer[ALM_ON_POINT])) alarm_on = !alarm_on;

      clk_temp = clk.hour*60 + clk.minute;
      alrm_temp = alrm.hour*60 + alrm.minute + snooze_time;

      if (alarm_on) {
        if (clk_temp == alrm_temp) {
          alarm_sound();
          if (button_pressed(SNOOZE_PIN, &pressed_pointer[SNOOZE_POINT])) {
            snooze_time += 9;
          }
        }
      } else {
        noTone(BUZZ);
        snooze_time = 0;
      }
    }

When `alarm_sound()` is cued, the piezo buzzer used for the alarm noise is turned on in intervals using the `tone()` function, provided in the standard Arduino libraries. The intervals of noise are determined by a timer of 0.5 seconds, having equal amounts of time in which the buzzer is on and off.

    //--Makes noise, etc for alarm
    //--Needs the "etc"
    void alarm_sound() {
      if (timer(500, &last_sound_time)) sound_on = !sound_on;
      if (sound_on) {
        tone(BUZZ, 1000);
      } else {
        noTone(BUZZ);
      }
    }

#### [NEXT PAGE: THE END](https://github.com/sunderrd/LED-Alarm-Clock/wiki/J.-The-End)
The pong game mode of the alarm clock provides a unique way of displaying the current time. The matrix displays an automated game of pong, in which the score of the game represents the current time.

![Pong game](https://github.com/sunderrd/LED-Alarm-Clock/blob/master/Images/Pong-1.JPG)

The `PONG` mode is driven by the `pong_master()` function. Through this function, the ball and paddles are moved by calling their respective functions when a timer of length equal to `PONG_FRAME_RATE`, defined as 250 in the header, returns true. By using this timer, the movements of the elements on the screen are kept at a reasonable speed and look more like the classic game that the clock is based on.

Following the repositioning of the ball and paddle elements, the `pong_master()` function calls the `add_pixel()` and `filled_rect()` functions to add the ball and paddles, respectively, to the drawing matrix, as well as the digits representing the scores via `write_score()`.

    //--Controls aspects of pong method
    //--Should be called during pong mode
    void pong_master() {
      color = YELLOW;
  
      if (timer(PONG_FRAME_RATE, &last_pong_time)) {
        move_ball();
        move_paddle();
      }

      //-Write everything
      add_pixel(ball_x, ball_y);
      filled_rect(1, 1, left_pad, 4);
      filled_rect(30, 1, right_pad, 4);
      write_score();
    }

### Moving the Ball

The `move_ball()` function handles the movement of the ball, as well as the reseting of the ball and the score increases when the ball goes past a paddle on either end.

Four variables track the position and movement of the ball:

    int ball_x, ball_y;
    int move_x, move_y;

Each time the function is called, the ball is moved one pixel forward in the direction specified by the `move_x` and `move_y` variables.

    //-Move ball one pixel
    ball_x += move_x;
    ball_y += move_y;

When the ball hits the top or bottom edges of the playing field, the the vertical movement direction is changed.

    //-Vertical bounce
    if (ball_y <= 5 || ball_y >= 15) move_y = -1*move_y;

The ball also has to bounce off the paddles when it comes into contact. To handle this, the ball is set to change directions and be moved two spaces away from the paddle if it moves *into* the paddle. This simulates the bouncing effect and simplifies the need to calculate the positions of the ball needed to make changes while the ball is next to the paddle in the manner that the vertical bounce takes when next to the edge of the screen.

    //-Bounce off paddle
    if (ball_x == 1 && ball_y >= left_pad && ball_y <= left_pad+3) {
      move_x = 1;
      ball_x += 2*move_x;
    }
    if (ball_x == 30 && ball_y >= right_pad && ball_y <= right_pad+3) {
      move_x = -1;
      ball_x += 2*move_x;
    }

Of course, the real changes are made when the ball goes out of bounds on the left and right edges of the screen. Anytime this occurs, the ball position is reset to its original starting position, as defined in the header, and the direction of movement is set to be all positive (moving toward the bottom right). In addition, when this occurs, the respective score is increased (the score on the side opposite the ball's departure from the screen).

    //-Respond when ball goes out of bounds
    if (ball_x < 0) {
      ball_x = BALL_X_START;
      ball_y = BALL_Y_START;
      move_x = 1;
      move_y = 1;
      right_score++;
    }
    if (ball_x > 31) {
      ball_x = BALL_X_START;
      ball_y = BALL_Y_START;
      move_x = 1;
      move_y = 1;
      left_score++;
    }

Lastly, the score is kept within the bounds of standard time, resetting either value to zero if it exceeds the maximum value of the time element (when the hours reach 24, they resets to zero; when the minutes reach 60, they resets to zero).

    //-Reset score when exceeds time maxes
    if (left_score > 23) left_score = 0;
    if (right_score > 59) right_score = 0;

### Moving the Paddles

Since the purpose of this display mode is to show the time in the form of the pong score, the paddles have to be able to move based on the time. Most of the time, they should be able to hit the ball back, and only miss when their corresponding score needs to increase due to a change in the current time. The `pong_master()` calls for the control of the paddles using `move_paddle()`.

The paddles have similar variables to the ball, but they are exclusively related to the y position, as the x position always remains the same:

    int left_pad, right_pad;
    int left_pad_move, right_pad_move;

In `move_paddle()`, the paddles are left stationary whenever the ball is moving away from them, and they only move if the ball is approaching their side. So long as the time and score match up, the paddle will move toward the ball. If not, the paddle will move to the bottom of the screen, unless the ball is going to bounce off the paddle in that position, in which case the paddle will move to the top of the screen.

    //-Move left paddle
    if (move_x < 0) {
      if (clk.minute == right_score) {
        if (left_pad+1 > ball_y) left_pad_move = -1;
        if (left_pad+1 < ball_y) left_pad_move = 1;
      } else {
        if (ball_x == 15) {
          if (ball_y > 5 && ball_y < 13 && move_y < 0) {
            left_pad_move = -1;
          } else {
            left_pad_move = 1;
          }
        }
      }
      left_pad += left_pad_move;
    }
  
    //-Move right paddle
    if (move_x > 0) {
      if (clk.hour == left_score) {
        if (right_pad+1 > ball_y) right_pad_move = -1;
        if (right_pad+1 < ball_y) right_pad_move = 1;
      } else {
        if (ball_x == 16) {
          if (ball_y > 5 && ball_y < 13 && move_y < 0) {
            right_pad_move = -1;
          } else {
            right_pad_move = 1;
          }
        }
      }
      right_pad += right_pad_move;
    }

To keep the paddle from moving out of bounds, the following code is included in `move_paddle()` to relocate the paddle to sitting on the edge of the screen if it is moved out of bounds:

    //-Keep paddles in bounds
    if (left_pad < 5) left_pad = 5;
    if (left_pad > 12) left_pad = 12;
    if (right_pad < 5) right_pad = 5;
    if (right_pad > 12) right_pad = 12;

One drawback to this method of incrementing the score in this mode is that the time is not exact, as the paddle will not begin to miss the ball until *after* the time has changed. It also causes the time change on the hours to be off by slightly more, as both the left and right scores are then incorrect and whichever direction the ball is moving will be the side that misses the ball. Therefore, the paddle could miss on the right and the hour could increase, while the minute count remains at 59 until the ball resets and misses on the left also.

### Score

To display the score, the `write_score()` function prints the numbers using the `write_num()` function at the top of the matrix.

    //--Displays score/time
    void write_score() {
      if (left_score < 10) {
        write_num(left_score, 11, 0, 1);
      } else {
        write_num(left_score/10, 7, 0, 1);
        write_num(left_score%10, 11, 0, 1);
      }
  
      if (right_score < 10) {
        write_num(right_score, 18, 0, 1);
      } else {
        write_num(right_score/10, 18, 0, 1);
        write_num(right_score%10, 22, 0, 1);
      }
    }

Unlike the basic digital clock, the pong clock does not display unnecessary zeros (i.e. "02" has an unnecessary zero and "2" does not).

### Background Operation

The method of time-keeping in this mode rely on the ball actually moving and scoring to occur. This means that the score wouldn't change while the mode is not being implemented, and therefore the time would not change while it is in other modes. To counter this, a background function, `pong_background()`, is used to update the score while it is in other modes.

    //--Keeps score up to date with clock when in other modes
    void pong_background() {
      left_score = clk.hour;
      right_score = clk.minute;
    }

The function is called by the `execute_mode()` function when `mode != PONG`.

#### [NEXT PAGE: THE ALARM](https://github.com/sunderrd/LED-Alarm-Clock/wiki/J.-The-Alarm)
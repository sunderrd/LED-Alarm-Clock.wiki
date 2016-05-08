The pong game mode of the alarm clock provides a unique way of displaying the current time. The matrix displays an automated game of pong, in which the score of the game represents the current time.

![Pong game]()

### Moving the Ball



### Moving the Paddles

Since the purpose of this display mode is to show the time in the form of the pong score, the paddles have to be able to move based on the time. Most of the time, they should be able to hit the ball back, and only miss when their corresponding score needs to increase due to a change in the current time. The `pong_master()` calls for the control of the paddles using `move_paddle()`.

In `move_paddle()`, the paddles are left stationary whenever the ball is moving away from them, and they only move if the ball is approaching their side.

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

a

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

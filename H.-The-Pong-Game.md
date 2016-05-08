The pong game mode of the alarm clock provides a unique way of displaying the current time. The matrix displays an automated game of pong, in which the score of the game represents the current time.

![Pong game]()

### Moving the Ball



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


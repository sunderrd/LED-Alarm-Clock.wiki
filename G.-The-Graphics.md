To display the given clock settings and modes, the two libraries provided by Adafruit were utilized ([RGBMatrix](https://github.com/adafruit/RGB-matrix-Panel) and [GFX](https://github.com/adafruit/Adafruit-GFX-Library)). The primary function used to display images was the `matrix.drawPixel()` function, which draws a single pixel to the screen at given coordinates and with a specific color.

    matrix.drawPixel(x, y, color);

The GFX library also features other drawing functions, such as drawing and filling various shapes and characters, however it only adds color to the given pixels and does not remove old images. Therefore, using these functions would require a separate removal function for each mode. To handle this, the alarm clock uses a new function, `draw()`, to write the whole screen based on an array of unsigned longs, which are each a bit mask of a column of pixels. *Note: I refer to this array as the "drawing matrix" later in this documentation.* For each bit in the unsigned longs, a value of `1` corresponds to that pixel being turned on, and every `0` indicates that the pixel should be off, or in this case, drawn as black. This allows the screen to remove old images and only display the current image.

    //--Draws image based on y[] globals
    void draw() {
      for (int i=0; i<32; i++) {
        for (int j=0; j<16; j++) {
          if ((y[i] & (1<<j)) != 0) {
            matrix.drawPixel(i, j, color);
          } else {
            matrix.drawPixel(i, j, BLACK);
          }
        }
      }
    }

This function only allows for a single color to be used on the whole display at a time, which meets the needs of all display modes, except the analog clock. Therefore, the analog clock uses the GFX functions, and incorporates pixel removal. For more on the analog mode, see [The Modes: Analog](https://github.com/sunderrd/LED-Alarm-Clock/wiki/H.-The-Modes#analog).

### Resets

Accompanying the `draw()` function are two reset functions, `reset_display()` and `clear_display()`. The former clears the values in the array of pixels by setting them to all to `0`. The latter resets these values, in addition to setting all pixels to black.

    //--Resets values of graphics globals to 0
    void reset_display() {
      for (int i=0; i<32; i++) {
        y[i] = 0;
      }
    }

    //--Clears screen and turns LEDs off
    void clear_display() {
      for (int i=0; i<32; i++) {
        y[i] = 65535;
      }
      color = BLACK;
      draw();
      reset_display();
    }

### Shapes

One helper function that was included was the `add_pixel()` function, which allows the addition of a single pixel into the array of pixels to be drawn easily, given an x and y coordinate of the new pixel to be added.

    //--Adds single pixel to global array
    void add_pixel(int add_x, int add_y) {
      if (add_x < 32 && add_x >= 0) {
        y[add_x] |= (1 << add_y);
      }
    }

Another helper function was the `filled_rect()` function. This function adds values to the drawing array that correspond to a filled rectangle, given the top left x and y values as well as the size of the rectangle in the x and y directions. The function utilizes the `add_pixel()` function mentioned above.

    //--Adds filled rectangle to global array
    void filled_rect(int left_x, int size_x, int top_y, int size_y) {
      for (int i=left_x; i<(left_x+size_x); i++) {
        for (int j=top_y; j<(top_y+size_y); j++) {
          add_pixel(i, j);
        }
      }
    }

### Numbers

Since one of the primary functions of an alarm clock is to display the time, one could say that displaying numbers is a slightly important aspect of its design. In this design, the function `write_num()` will add a number 0-9 to the drawing matrix. *Note: If a number that is not in the range of 0-9, nothing will be displayed. This implies that when using this function on double-digit numbers, they must be modified to display each digit individually.*

The function takes parameters for the number being displayed, the x and y coordinates of the top left pixel of the desired location of the number, and a size of 1 or 2. A size 1 number has width of 3 and height of 5 pixels, while a size 2 has a width of 6 and height of 10 pixels.

    //--Adds number to screen at given position
    //--Position given as top left coordinate
    //--Size given as 1 or 2
    void write_num(int num, int pos_x, int pos_y, byte num_size) {
      if (num < 10 && num >= 0) {
        for (int i=0; i<3*num_size; i++) {
          for (int j=0; j<5*num_size; j++) {
            if (chars[num].y[i/num_size] & (1<<(j/num_size)))   y[pos_x + i] |= (1 << (pos_y+j));
          }
        }
      }
    }

The arrangement of each pixel needs to be defined for each of the possible digits. To do this, an array of ints corresponding to the rows of columns of the digits is contained in a struct called `Number`, similar to the drawing array used for the main graphics. An array of 10 `Number`s called `chars[]` is then used to store the data for each digit. The values for each of these are assigned during the `setup()` process, with the `chars_setup()` function. All of these are defined in the header file.

    //---Code definining values used to draw numbers---//
    typedef struct {
        int y[5];
    } Number;
    
    Number chars[10];

    void chars_setup() { //numbers appear rotated due to bitshift process
        chars[0].y[0] = 0b11111;
        chars[0].y[1] = 0b10001;
        chars[0].y[2] = 0b11111;
    
        chars[1].y[0] = 0b00000;
        chars[1].y[1] = 0b00000;
        chars[1].y[2] = 0b11111;
    
        chars[2].y[0] = 0b11101;
        chars[2].y[1] = 0b10101;
        chars[2].y[2] = 0b10111;
    
        chars[3].y[0] = 0b10101;
        chars[3].y[1] = 0b10101;
        chars[3].y[2] = 0b11111;
    
        chars[4].y[0] = 0b00111;
        chars[4].y[1] = 0b00100;
        chars[4].y[2] = 0b11111;
    
        chars[5].y[0] = 0b10111;
        chars[5].y[1] = 0b10101;
        chars[5].y[2] = 0b11101;
    
        chars[6].y[0] = 0b11111;
        chars[6].y[1] = 0b10101;
        chars[6].y[2] = 0b11101;
    
        chars[7].y[0] = 0b00001;
        chars[7].y[1] = 0b00001;
        chars[7].y[2] = 0b11111;
        
        chars[8].y[0] = 0b11111;
        chars[8].y[1] = 0b10101;
        chars[8].y[2] = 0b11111;
    
        chars[9].y[0] = 0b10111;
        chars[9].y[1] = 0b10101;
        chars[9].y[2] = 0b11111;
    }
    //-----------END-------------//

### Colors

The LED matrix is extremely bright when powered at full capacity, even for the darkest colors. This makes it impractical to use high-brightness colors, as alarm clock are often expected to function in the dark. Therefore, since the display can only practically use the lowest-brightness colors for this project, the 8 available colors were defined in the header as constants:

    //--Colors
    const int BLACK = matrix.Color333(0,0,0);
    const int YELLOW = matrix.Color333(1,1,0);
    const int RED = matrix.Color333(1,0,0);
    const int BLUE = matrix.Color333(0,0,1);
    const int GREEN = matrix.Color333(0,1,0);
    const int AQUA = matrix.Color333(0,1,1);
    const int WHITE = matrix.Color333(1,1,1);
    const int PURPLE = matrix.Color333(1,0,1);

#### [NEXT PAGE: THE MODES](https://github.com/sunderrd/LED-Alarm-Clock/wiki/H.-The-Modes)
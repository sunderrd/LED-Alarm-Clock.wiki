To display the given clock settings and modes, the two libraries provided by Adafruit were utilized ([RGBMatrix]() and [GFX]()). The primary function used to display images was the `matrix.drawPixel()` function, which draws a single pixel to the screen at given coordinates and with a specific color.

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


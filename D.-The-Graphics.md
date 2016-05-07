To display the given clock settings and modes, the two libraries provided by Adafruit were utilized ([RGBMatrix](https://github.com/adafruit/RGB-matrix-Panel) and [GFX](https://github.com/adafruit/Adafruit-GFX-Library)). The primary function used to display images was the `matrix.drawPixel()` function, which draws a single pixel to the screen at given coordinates and with a specific color.

    matrix.drawPixel(x, y, color);

The GFX library also features other drawing functions, such as drawing and filling various shapes and characters, however it only adds color to the given pixels and does not remove old images. Therefore, using these functions would require a separate removal function for each mode. To handle this, the alarm clock uses a new function, `draw()`, to write the whole screen based on an array of unsigned longs, which are each a bit mask of a column of pixels. For each bit in the unsigned longs, a value of `1` corresponds to that pixel being turned on, and every `0` indicates that the pixel should be off, or in this case, drawn as black. This allows the screen to remove old images and only display the current image.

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

This function only allows for a single color to be used on the whole display at a time, which meets the needs of all display modes, except the analog clock. Therefore, the analog clock uses the GFX functions, and incorporates pixel removal. For more on the analog mode, see [The Modes: Analog](https://github.com/sunderrd/LED-Alarm-Clock/wiki/E.-The-Modes#analog).


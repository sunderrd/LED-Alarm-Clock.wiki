![The LED Matrix](https://cdn-learn.adafruit.com/guides/images/000/000/163/medium800/rgbmatrix.jpg?1448301087)  
*[Image from [Adafruit](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/overview)]*

The alarm clock uses a 16 x 32 pixel LED matrix, sold by Adafruit, as the primary display. The display is designed to be operated alongside an FPGA or other high-speed device, however it is capable of being controlled Arduino Uno by using the Adafruit libraries. The matrix is capable of 12-bit color and can also be coupled with a second 16 x 32 matrix to create a 32 x 32 pixel display.

### The Wiring

To power the LED matrix, a separate power source is required, as it requires a minimum of 2A, while the Arduino Uno cannot supply more than 1A. A 4A switching power supply and screw terminal adapter power the matrix, via a jumper cable provided with the matrix.

![Power cables](https://cdn-learn.adafruit.com/assets/assets/000/002/941/original/led_matrix_power-cable.jpg?1396789224)  
*[Image from [Adafruit](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/powering)]*

![Screw Terminal](https://cdn-learn.adafruit.com/assets/assets/000/002/942/large1024/led_matrix_3232jack.jpg?1396789232)  
*[Image from [Adafruit](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/powering)]*

The matrix is connected to the Arduino via a ribbon cable and use 8 digital pins and 4 analog pins, with four matrix pins connected to an Arduino ground pin. To view the exact pin connections, see [LED Matrix: Connecting With Jumper Wires](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/connecting-with-jumper-wires).

![Matrix pins](https://cdn-learn.adafruit.com/assets/assets/000/023/767/medium640/led_matrix_socket1.png?1426305716)  
*[Image from [Adafruit](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/new-wiring)]*

![Arduino Pins](https://cdn-learn.adafruit.com/assets/assets/000/023/918/medium640/led_matrix_plug-oe.png?1426541287)  
*[Image from [Adafruit](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/connecting-with-jumper-wires)]*

## The Code

To operate the matrix from the Arduino, two libraries provided by Adafruit were used: [RGB Matrix Panel Library](https://github.com/adafruit/RGB-matrix-Panel) and [Adafruit GFX Library](https://github.com/adafruit/Adafruit-GFX-Library).

To use these libraries, the following declaration was made in the header:

    RGBmatrixPanel matrix(A, B, C, CLK, LAT, OE, false);

In addition, to use the `matrix`, the following code had to be included in the main `setup()` function:

    matrix.begin();

The primary function used from the library is the `drawPixel()` function:

    matrix.drawPixel(x, y, color);

Additional functions used include:

    matrix.drawLine(x1, y1, x2, y2, color);

    matrix.drawCircle(center_x, center_y, radius, color);

These functions, provided by Adafruit, write the pixels on top of the previous changes, and therefore can lead to ghosting problems. To solve this, many of the available functions provided by the library were not utilized. For more on the graphics code, see [The Graphics](https://github.com/sunderrd/LED-Alarm-Clock/wiki/G.-The-Graphics)

###### For more information on how the LED matrix works, see [How the Matrix Words](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/how-the-matrix-works).

#### [NEXT PAGE: THE CIRCUIT](https://github.com/sunderrd/LED-Alarm-Clock/wiki/D.-The-Circuit)

## The Sources:

- [LED Matrix](https://www.adafruit.com/product/420)
- [Screw Terminal Adapter](https://www.adafruit.com/product/368)
- [Power Supply](https://www.adafruit.com/products/1466)
- [Adafruit Matrix Documentation](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/overview)
    - [Power](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/powering)
    - [Wiring](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/connecting-with-jumper-wires)
    - [Library Guide](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/library)
- [LED Matrix Library](https://github.com/adafruit/RGB-matrix-Panel)
- [Adafruit GFX Library](https://github.com/adafruit/Adafruit-GFX-Library)
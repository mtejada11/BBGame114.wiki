The BBGame114Lib library is an Arduino library that allows the [BBGame114 device](https://github.com/mtejada11/BBGame114/blob/master/README.md) to be programmed with higher level methods/functions than the Arduino `digitalWrite` and `digitalRead` functions. This library includes functionality to clear the display, light up pixels, draw lines, draw text and scroll the display. The library also includes functionality to use the buttons and piezoelectric speaker.

To use the this library in an Arduino .ino sketch, add the following line at the top of the sketch:

`#include "BBGame114.h"`

(This library also includes classes and methods/functions defined in `BBGame114SpaceInv.h` that are used to implement a Space Invader-like game. This part of the library is not documented yet, but its use is demonstrated in the coding exercises.)

# Installation in Arduino IDE

To install this library in the Arduino IDE:
1. Download [BBGame114Lib.zip](https://github.com/mtejada11/BBGame114/blob/master/Lib/BBGame114Lib.zip?raw=true) from this repository
2. In Arduino IDE, go to **Sketch**  >  **Include Library**  >  **Add .ZIP Library...**
3. Find downloaded file and press OK

# Class Display

Class that abstracts the BBGame114 LED matrix as a display, with methods/functions to clear the display, draw pixels, draw horizontal or vertical lines and draw text.

## Public Methods

| Method | Description |
| --- | --- |
| `Setup` | `void Setup(byte numCols, byte numRows)` <br> Initializes a `Display` object. This method must be called first. Internally, this method calls the Arduino `pinMode(...,OUTPUT)` function for all row and column control lines of the LED matrix. Arduino pins D8, D9, D11, D12 are used to enable the LED matrix rows, and pins D2, D3, D4, D5, D6, D7, A5, A4, A3, A2, A1 are used to drive the LED matrix columns. |
| `Clear` | `void Clear()` <br> Clears the LED matrix by turning off all LEDs. |
| `SetPixel` | `byte SetPixel(byte x, byte y, byte c = 1)` <br> Turns LED at position `(x,y)` on or off. If `c` is omitted as in `SetPixel(x,y)`, the LED is turned on. To turn an LED off, use `SetPixel(x,y,0)`. Return value is the value the display buffer byte after change. |
| `hLine` | `void hLine(byte y, byte x1 = 255, byte x2 = 255)` <br> Turns LEDs on in a horizontal line at vertical position `y`. If `x1` and `x2` are omitted as in `hLine(y)`, the entire row of LEDs is turned on. Parameter `x1` indicates starting *x* coordinate, and parameter `x2` indicates ending *x* coordinate. For `x1` and `xy2`, value `255` indicates absent value. |
| `vLine` | `void vLine(byte x, byte y1 = 255, byte y2 = 255)` <br> Turns LEDs on in a vertical line at horizontal position `x`. If `y1` and `y2` are omitted as in `vLine(x)`, the entire column of LEDs is turned on. Parameter `y1` indicates starting *y* coordinate, and parameter `y2` indicates ending *y* coordinate. For `y1` and `y2`, value `255` indicates absent value. |
| `hShift` | `void hShift(byte dir = 0, bool wrap = false)` <br> Shifts entire image in LED matrix horizontally by one pixel. If `dir` and `wrap` are omitted, image is shifted left by one pixel without wrapping. Parameter `dir` indicates left shift with `0` and right shift with `1`. Parameter `wrap` indicates wrapping around of image with `true`, otherwise pixels are not wrapped around when shifting. |
| `vShift` | `void vShift(byte dir = 0, bool wrap = false)` <br> Shifts entire image in LED matrix vertically by one pixel. If `dir` and `wrap` are omitted, image is shifted up by one pixel without wrapping. Parameter `dir` indicates upward shift with `0` and downward shift with `1`. Parameter `wrap` indicates wrapping around of image with `true`, otherwise pixels are not wrapped around when shifting. |

## Public Members

| Member| Description |
| --- | --- |
| `numCols` | `byte numCols` <br> Number of columns that LED matrix has been initialized for. |
| `numRows` | `byte numRows` <br> Number of rows that LED matrix has been initialized for. |

## Additional Public Methods

| Method | Description |
| --- | --- |
| `SetByte` | `void SetByte(byte x, byte bits)` <br> Sets a full byte of bit values in `bits` at column `x` of the LED matrix. This method is used by `class TextDisplay` to copy the 3x4 dot-matrix font patterns to the LED matrix. |
| `MakeBit` | `static byte MakeBit(byte y)` <br> Returns a byte value with a single bit set at the position corresponding to y coordinate `y`. This method is used by `class Laser` of the Space Invaders game to create a bit mask for collision detection between the pixels of the firing laser and of the advancing aliens. |
| `SetSlowdown` | `void SetSlowdown(byte factor)` <br> Sets a factor by which to slow down the multiplexing of the LED matrix rows. By default, the LED matrix row multiplexing runs at its maximum rate. If `factor` is set to `2`, then it is slowed down by a factor of 2, and so on. This is useful for demonstration purposes. |

# Class TextDisplay

Class to write text characters to the LED matrix, with methods/functions to display static or scrolling text.

## Public Methods

| Method | Description |
| --- | --- |
| Constructor | `TextDisplay(Display& display)` <br> Constructor that creates and initializes a `TextDisplay` object. The argument `display` is used to pass in a `Display` object through which the text will be drawn. |
| `DisplayText` | `void DisplayText(String s, int pos = 0)` <br> This method/function displays the text string `s` on the LED matrix starting at column position `pos`. |
| `DisplayTextCentered` | `void DisplayTextCentered(String s)` <br> This method/function displays the text string `s` on the LED matrix. The text is centered on the LED matrix. |
| `ScrollText` | `void ScrollText(String s, int counter)` <br> This method/function displays the text string `s` on the LED matrix as a scrolling text display. This method/function should be called repeatedly while incrementing the value of `counter` in order to scroll the text. When the value of `counter` is 0, the text will be just outside the right edge of the LED matrix. Incrementing `counter` by 1 scrolls the text display to the left by 1 pixel. |
| `GetWidth` | `int GetWidth(String s)` <br> Returns the width of the text string `s` in pixels. |
| `GetScrollWidth` | `int GetScrollWidth(String s)` <br> Returns the total width in pixels the required for stepping the scrolling text string of text string `s` when using `ScrollText`. |

# Class Buttons

Class that simplifies the use of the pushbuttons on the BBGame114 board. 

## Public Constants

| Constant | Description |
| --- | --- |
| `BTN1` | Button on left side of BBGame114 board. |
| `BTN1` | Button on bottom right side of BBGame114 board. |
| `BTN3` | Button on top right side of BBGame114 board. |

## Public Methods

| Method | Description |
| --- | --- |
| `Setup` | `void Setup()` <br> Initializes a `Buttons` object. This method/function must be called first. Internally, this method calls the Arduino `pinMode(...,INPUT)` function for three button input pins. Arduino pins A0, A7, A6 are used for button input. |
| `BtnPressed` | `bool BtnPressed(byte i)` <br> Returns `true` if button `i` is being pressed down. Internally, the state of the pressed buttons is saved, and a value of `true` will be returned only once for each button press. A value of `false` will be returned subsequently until a button is released. |

# Class Sound

Class to generate sound tones through the piezoelectric speaker on the BBGame114 board. 

## Public Methods

| Method | Description |
| --- | --- |
| `Setup` | `void Setup()` <br> Initializes a `Sound` object. This method/function must be called first. Internally, this method calls the Arduino `pinMode(...,OUTPUT)` function for the pin driving the speaker. Arduino pin D10, which has PWM capability, is used to drive the speaker. |
| `StartSound` | `void StartSound(byte tone, byte duration, bool noisy = false)` <br> This method/function starts a sound with the PWM output driven at value `tone` and for the number of updates given by `duration`. The flag `noisy` can be set to add a small interruption of the PWM output on every other update. |
| `Update` | `void Update()` <br> This method/function must be called regularly so that the class can function. |

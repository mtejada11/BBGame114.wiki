To use the this library in an Arduino .ino sketch, add the following line at the top of the sketch:

`#include "BBGame114.h"`

This library contains the following classes and definitions:

# Class Display

Class that abstracts the BBGame114 LED matrix as a display, with methods/functions to Clear the display, draw pixels, draw horizontal or vertical lines and draw text.

## Public Methods

| Method | Description |
| --- | --- |
| `Setup` | `void Setup(byte numCols, byte numRows)` <br> Initializes a Display object. This method must be called first. Internally, this method calls the Arduino `pinMode(...,OUTPUT)` function for all row and column control lines of the LED matrix. |
| `Clear` | `void Clear()` <br> Clears the LED matrix by turning off all LEDs. |
| `SetPixel` | `byte SetPixel(byte x, byte y, byte c = 1)` <br> Turns LED at position `(x,y)` on or off. If `c` is omitted as in `SetPixel(x,y)`, the LED is turned on. To turn an LED off, use `SetPixel(x,y,0)`. Return value is the value the display buffer byte after change. |
| `hLine` | `void hLine(byte y, byte x1 = 255, byte x2 = 255)` <br> Turns LEDs on in a horizontal line at vertical position `y`. If `x1` and `x2` are omitted as in `hLine(y)`, the entire row of LEDs is turned on. Parameter `x1` indicates starting *x* coordinate, and parameter `x2` indicates ending *x* coordinate. For `x1` and `xy2`, value `255` indicates absent value. |
| `vLine` | `void vLine(byte x, byte y1 = 255, byte y2 = 255)` <br> Turns LEDs on in a vertical line at horizontal position `x`. If `y1` and `y2` are omitted as in `vLine(x)`, the entire column of LEDs is turned on. Parameter `y1` indicates starting *y* coordinate, and parameter `y2` indicates ending *y* coordinate. For `y1` and `y2`, value `255` indicates absent value. |
| `hLine` | `void hLine(byte y, byte x1 = 255, byte x2 = 255)` <br> Turns LEDs on in a horizontal line at vertical position `y`. If `x1` and `x2` are omitted as in `hLine(y)`, the entire row of LEDs is turned on. Parameter `x1` indicates starting *x* coordinate, and parameter `x2` indicates ending *x* coordinate. For `x1` and `xy2`, value `255` indicates absent value. |
| `hShift` | `void hShift(byte dir = 0, bool wrap = false)` <br> Shifts entire image in LED matrix horizontally by one pixel. If `dir` and `wrap` are omitted, image is shifted left by one pixel without wrapping. Parameter `dir` indicates left shift with `0` and right shift with `1`. Parameter `wrap` indicates wrapping around of image with `true`, otherwise pixels are not wrapped around when shifting. |
| `vShift` | `void vShift(byte dir = 0, bool wrap = false)` <br> Shifts entire image in LED matrix vertically by one pixel. If `dir` and `wrap` are omitted, image is shifted up by one pixel without wrapping. Parameter `dir` indicates upward shift with `0` and downward shift with `1`. Parameter `wrap` indicates wrapping around of image with `true`, otherwise pixels are not wrapped around when shifting. |

## Public Members

| Method | Description |
| --- | --- |
| byte numCols | byte numCols <br> Number of columns that LED matrix has been initialized for. |
| byte numRows | byte numRows <br> Number of rows that LED matrix has been initialized for. |

## Public Members

void SetByte(byte x, byte bits);
static byte MakeBit(byte y)
void SetSlowdown(byte factor)
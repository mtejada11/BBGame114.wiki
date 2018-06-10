To use the this library in an Arduino .ino sketch, add the following line at the top of the sketch:

`#include "BBGame114.h"`

This library contains the following classes and definitions:

`class Display`
Class that abstracts the BBGame114 LED matrix as a display, with methods/functions to Clear the display, draw pixels, draw horizontal or vertical lines and draw text.

| Method | Description |
| --- | --- |
| `Setup` | `void Setup(byte numCols, byte numRows)` <br> Initializes a class Display variable object so that it can be used. This method must be called first before any others are called. Internally, this method calls the Arduino `pinMode(...,OUTPUT)` function for all row and column control lines of the LED matrix. |
| `Clear` | `void Clear()` <br> Clears the LED matrix by turning off all LEDs. |

`byte SetPixel(byte x, byte y, byte c = 1)`

void SetByte(byte x, byte bits);
void vLine(byte x, byte y1 = 255, byte y2 = 255)
void hLine(byte y, byte x1 = 255, byte x2 = 255)
void hShift(byte dir = 0, bool wrap = false)
void vShift(byte dir = 0, bool wrap = false)
byte numCols
byte numRows
static byte MakeBit(byte y)
void SetSlowdown(byte factor)
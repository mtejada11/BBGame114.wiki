The typical 830-point solderless breadboard consists of two terminal strips of 63 columns of contact points. The bottom terminal area corresponds to the five contact point rows a, b, c, d, e. The top terminal area corresponds to the five contact point rows f, g, h, i, j. At the top of the breadboard, there is one positive/negative bus strip that runs the entire horizontal length of the breadboard. At the bottom of the breadboard, there is another positive/negative bus strip that runs the entire horizontal length of the breadboard. 

**NOTE**: Some breadboard manufacturers will have different labels or numbering for the contact point columns, rows and bus strip. If that is the case, adjust these instructions accordingly.

**NOTE**: For this project, the top and bottom bus strips will **not** be used for power. All four lines will be used as ground return lines.

![BBGame114 breadboard layout](https://github.com/mtejada11/BBGame114/raw/doc/Build/BBGame114%20breadboard%20layout.png)

For this project, four LED rows R1 through R4 are defined. In addition, eleven LED column areas C1 through C11 are defined. Each LED column area spans 3 contact point columns, and these are defined as X, Y, Z at each LED column.

The Arduino Nano board is placed on the left edge of the breadboard straddling from row b to row f, and its pins are inserted from column 1 to column 15. Arduino pins D12 and D13 are inserted at column 1, and pins VIN and TX are inserted at column 15. The USB connector is on the left edge of the breadboard.
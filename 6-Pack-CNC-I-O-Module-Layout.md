# The 6 Pack has 5 CNC I/O Module

### Overview

The modules arrangement attempts to use the pins in the most flexible way possible. Some pins are input or output only, so that restricts what can be used. Where possible those restricted pins are placed in the highest numbered I/O position. This allows a little more modules flexibility. The numbers and restrictions are also printed on the PCB.

Pins 5 through 8 are the same on all modules. This allows for future features, such as bused data and master on/off. No modules have these features yet.

### CNC I/O Module #1

This module used ESP32 input only pins on 3 and 4. Therefore, it is restricted to **input only** modules if you are using those pins. The pins can also be internally wired via jumper shunts to StallGuard pins. They are labeled with those motors for reference. **Important Note:** The labels X,Y,Z & A) are just for reference to the motor driver sockets. You could define them to whatever you want (XXYY, for example)

1. GPIO_NUM_33 (X Limit)
2. GPIO_NUM_32 (Y Limit)
3. GPIO_NUM_35 (Z_LIMIT) (Input Only)
4. GPIO_NUM_34 (A_LIMIT) (Input Only)

### CNC I/O Module #2

This module used ESP32 input only pins on 3 and 4. Therefore, it is restricted to **input only** modules if you are using those pins.

1. GPIO_NUM_2
2. GPIO_NUM_25
3. GPIO_NUM_39 (B Limit) (Input Only)
4. GPIO_NUM_36 (C Limit) (Input Only)

### CNC I/O Module #3

1. GPIO_NUM_26
2. GPIO_NUM_4
3. GPIO_NUM_16
4. GPIO_NUM_27

### CNC I/O Module #4

This module is a special case. It re-uses the bused pin (5 through 8) on Pins (1 through 4). You can only use this socket if you are not using the bused pins on other sockets.

1. GPIO_NUM_14
2. GPIO_NUM_13
3. GPIO_NUM_15
4. GPIO_NUM_12

### CNC I/O Module #5

This module used shift register output only pins. Therefore, it is restricted to **output only** modules. These pins also cannot do PWM. 

1. I2SO(24) (Output Only)
2. I2SO(25) (Output Only)
3. I2SO(26) (Output Only)
4. I2SO(27) (Output Only)

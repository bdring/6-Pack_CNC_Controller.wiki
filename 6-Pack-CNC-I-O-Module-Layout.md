# The 6 Pack has 5 CNC I/O Module

### Overview



### CNC I/O Module #1

This module used ESP32 Input Only Pins. Therefore, it is restricted to **input only** modules. The pins can also be internally wired via jumper shunts to StallGuard pins. They are labeled with those motors for reference. **Important Note:** The labels X,Y,Z & A) are just for reference to the motor driver sockets. You could define them to whatever you want (XXYY, for example)

1. GPIO_NUM_33 (X Limit)
2. GPIO_NUM_32 (Y Limit)
3. GPIO_NUM_35 (Z_LIMIT)
4. GPIO_NUM_34 (A_LIMIT)

### CNC I/O Module #2

1. GPIO_NUM_2
2. GPIO_NUM_25
3. GPIO_NUM_39
4. GPIO_NUM_36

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

1. I2SO(24)
2. I2SO(25)
3. I2SO(26)
4. I2SO(27)

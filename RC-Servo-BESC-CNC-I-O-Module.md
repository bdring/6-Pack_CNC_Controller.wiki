
# RC Servo/BESC CNC I/O module

<img src="https://user-images.githubusercontent.com/189677/89815861-1b750b00-db0b-11ea-9edd-87b997e162f7.jpg" width="300">

![](http://www.buildlog.net/blog/wp-content/uploads/2020/04/besc_spindle.jpg)
[Photo Credit](http://www.mycncuk.com/threads/3793-Diy-Brushless-Spindle)

### Overview

This module allows control of up to (4) RC Servos. You can also connect a BESC (Brushless Electronic Speed Controller) for use as a spindle. There is a switch to set where the power comes from. You can either use the 5V coming from the main controller or the terminal block. The internal 5V is limited by what current the controller and single header pin can provide. The terminal block can be used to provide a lot of current and higher voltages if your servos can handle it. 

 - [More RC Servo Info](https://github.com/bdring/Grbl_Esp32/wiki/Servo-Axis-Feature)
 - [More BESC Info](https://github.com/bdring/Grbl_Esp32/wiki/BESC-Spindle-Feature)


Example machine definition 

```C++
// For Module Socket #3 BESC on #1 on A,B,& C axis RC Servos on pins 2,3,& 4.
#define SPINDLE_TYPE            SPINDLE_TYPE_BESC // Default...Be sure to set $Spindle/Type=BESC
#define SPINDLE_OUTPUT_PIN      GPIO_NUM_26

#define A_SERVO_PIN             GPIO_NUM_4
#define A_SERVO_RANGE_MIN       0.0
#define A_SERVO_RANGE_MAX       10.0

#define B_SERVO_PIN             GPIO_NUM_16
#define B_SERVO_RANGE_MIN       0.0
#define B_SERVO_RANGE_MAX       20.0

#define C_SERVO_PIN             GPIO_NUM_27
#define C_SERVO_RANGE_MIN       0.0
#define C_SERVO_RANGE_MAX       15.0
```
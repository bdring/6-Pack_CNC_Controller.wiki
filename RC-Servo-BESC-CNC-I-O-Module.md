
RC Servo/BESC CNC I/O module


<img src="https://user-images.githubusercontent.com/189677/89815861-1b750b00-db0b-11ea-9edd-87b997e162f7.jpg" width="300">

### SPINDLE_TYPE_BESC

![](http://www.buildlog.net/blog/wp-content/uploads/2020/04/besc_spindle.jpg)
[Photo Credit](http://www.mycncuk.com/threads/3793-Diy-Brushless-Spindle)

This is a RC type brushless DC speed controller. It uses a special PWM signal to control the speed of a motor. The motors are very strong, and low cost. The actual speed might not be very accurate though.

[See this page for more details](https://github.com/bdring/Grbl_Esp32/wiki/BESC-Spindle-Feature)

Example machine definition 

```C++
#define SPINDLE_TYPE            SPINDLE_TYPE_BESC
#define SPINDLE_OUTPUT_PIN      GPIO_NUM_26
```
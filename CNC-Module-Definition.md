### Overview

This is an attempt to define a standard for plug in modules for small CNC machines. These modules could be for....

- **Inputs** Connector or terminal blocks for switches. These could have optos, R/C filters, etc.
- **Spindles** These could be for RS485 VFDs, 5V PWM, 0-10V analog, etc
- **Accessories** Coolant controls, relays, vacuums, toolchangers, etc
- **Motion Control** RC Servos, Closed loop DC motors, things that are larger than StepStick footprint.
- **I/O expansion** Add more I/O via I2C, etc
- **Displays**
- **Whatever**

This will allow you to design one controller and support a lot of different machines.

![](http://www.buildlog.net/blog/wp-content/uploads/2020/06/20200618_132013.jpg)

### Schematic

Here is the basic schematic. It has 4 I/O pins, Gnd, 5V and VMot. VMot is determined by the user, but is generally 12V or 24V. If you need less than 4 I/O pins, use them starting at pin 1.

![](http://www.buildlog.net/blog/wp-content/uploads/2020/06/spindle_module_schem2.png)

Depending on your controller, the available pins may be GPIO, input only or output only. Try to put the most complex features first (pin1) and less complex ones later. For example. If your module requires a PWM and an basic output pin, put the PWM on pin1. This will help people with limited I/O capabilities have the best chance of being able to support the most modules.

If you need a special voltage, like 3.3V, you will need to generate that on the board. You should pull no more than about 1 amp from either the 5V or VMot. If you need more current, you should bring that in on an edge connector.

### Dimensions

Here are the dimensions. The mounting hole is not connected to ground on the controller side. The side with the hole is assumed to be the board edge side. and should have most of the external connections.

![](http://www.buildlog.net/blog/wp-content/uploads/2020/06/spindle_module_dims2.png)

In general you can use both sides of the board. The space between boards is about 9mm.

### Module Pitch

Try to put the module on a 1.30". This could allow for dual wide modules in the future.
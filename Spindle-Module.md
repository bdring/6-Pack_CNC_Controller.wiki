### Overview

This is an attempt to make a standardized socket to control a wide variety of spindles and accessories. It is not designed to power any type of spindle with any current. If you need a source of power, you must put the input for that on the module. The ESP32 is 3.3V logic, but external logic could be 5V. Try to make the circuit compatible with both voltages.

### Schematic

Here is the basic schematic. It has 4 I/O pins, Gnd, 5V and VMot. VMot is determined by the user, but is generally 12V or 24V. Ignore the right side and the names applied. That is dependent on the module function. If you need less than 4 I/O pins, use them starting at pin 4.

![](http://www.buildlog.net/blog/wp-content/uploads/2020/05/spindle_module_schem.png)

### Dimensions

Here are the dimensions. The mounting hole is not connected to ground on the controller side. The side with the hole is assumed to be the board edge side. and should have most of the external connections.

![](http://www.buildlog.net/blog/wp-content/uploads/2020/05/spindle_module_dims.png)

### Planned module

* PWM/Laser This has a 5V PWM, Ebable and Direction signal
* RS485 Modbus: For use with VFDs
* 0-10V Output: Some speed controllers use this.
* Relay: For use with AC and DC spindles
* Need to figure out a solution to dealing with StepStick using pins for MS1,MS2,MS3 and Trinamic using them for SPI. Possible solutions.
  * Jumpers: 1 set of 3 jumpers would probably do it.
  * Separate SPI from ESP32. Simple, but uses precious ESP32 pins.
  * Bit Bang from I2C. Cannot return status, so a non-starter really.
  * Second microcontroller. Cheap, but requires second firmware and upload. OTA issues?

![](http://www.buildlog.net/blog/wp-content/uploads/2020/05/driver_socket.png)

* Renumber Shift register pins
* Fix via in some shift register pads
* JTAG has a pin labeled 27 on the bottom. It is actually N/C
 
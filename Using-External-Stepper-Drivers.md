# Using External Stepper Drivers

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/08/leadshine.png" width="400">

### Assembly

The boards are so simple, I don't want to raise the price and lead time by getting them assembled. 

Assemble as shown. It is easiest if you solder the 3 pin connector before the 8 pin connectors.

<img src="https://user-images.githubusercontent.com/189677/91339544-419dda80-e79c-11ea-9270-7b544aa2c737.jpg" width="300">

### Setting the voltage

Most external drivers use opto isolation for the step, direction and enable signals. Those typically require 5V. Some will also operate on 3.3V, but for best performance, they should be operated at 5V. The 6 Pack controller uses I2S drivers for those signals and can output 3.3V or 5V. This is selected by putting the Vcc jumper (center of controller) on the 5V side.

**Note:** The 5V power is derived from the controller's main power input terminal block, so that must always be on when in use, even if the ESP32 is power via USB. 

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/08/20200806_182032.jpg" width="400">

This will cause all step, direction and enable signals going to the stepper drivers to be 5V. It also affects the SPI CS signal to be 5V, but that is not used with external drivers. The I2SO(24) through I2SO(27) pins on CNC I/O Module #5 will also be 5V.

- Place all 3 MS/SPI jumpers on the MS side.
- Place the TMC5160 jumper on the default side.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/08/20200806_181946.jpg" width="400">



### Connecting the Drivers

##### Hardwiring

You can manually wire the drivers to the sockets. Here are the pinouts for the sockets.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/08/hardwire.png" width="300">

##### Adapter Boards

You can use [adapter boards](https://github.com/bdring/6-Pack_CNC_Controller/tree/master/External_Driver_Adapter/V0p5) that re-route the signals to the terminal blocks. The drivers will operate with a common signal going to the negative side (default) of the optos or the positive side. Set the jumper on the adapter board for your choice for the common signal (Vcc or Gnd).

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/08/common_pin.png" width="400">

Wire to the external driver per below. You will have to daisy chain the common signal.



<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/08/connections.png" width="400">

Common ground wiring is shown in the image below. Notice the common wire (black) loops through all the (-) sides of the signals.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/07/20200712_090140-scaled.jpg" width="600">

### Inverted Signals

Many drivers that use opto isolators require an inverted signal. This is because the optos invert the signal. There are 2 ways to do this on most drivers.

You can invert the step and direction pulses with the $Stepper/StepInvert=XYZABC setting (set only the letters you want inverted. The direction signal can also be inverted with $Stepper/DirInvert=XYZABC.

A second, and possibly better, way it to change the wiring from common cathode (-) to common anode (+).


<img src="https://user-images.githubusercontent.com/189677/91583070-4a1a2080-e916-11ea-8237-a6aff2fb2258.png" width="400">
<img src="https://user-images.githubusercontent.com/189677/91583084-4e463e00-e916-11ea-9b2b-9b46ba4f9fb6.png" width="400">

### Mixing Driver Types

You can mix external drivers and standard StepStick style drivers, but you should not use Trinamic SPI type drivers. They send signals back to the ESP32 and the ESP32 is not compatible with the 5V Vcc setting.

If you must use Trinamic and external drivers you can use [these drivers with a level shifter](https://www.tindie.com/products/33366583/external-stepper-motor-driver-ver-11/). Set the logic voltage at 3.3V.


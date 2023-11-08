<img src="https://user-images.githubusercontent.com/189677/93836299-ee5a6300-fc47-11ea-8398-9aaca2ea094e.jpg" width="400">

This module is designed to be very robust against noise and voltage spikes on (4) switch inputs. The signal enters through an optocoupler, goes  through a little filtering and then through a Schmitt trigger. It has 3 terminals per switch (Signal, 5V and Gnd). This can be used with basic 2 terminal switches, 3 wire reprap style switches, Many types of 3 wire optical vane type switches and 3 wire, 5v NPN proximity switches.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/07/switch_types.png" width="600">

### Overview

The switches connect to a fully isolated optocoupler. A simple switch completes the circuit from pin 1 to pin 2. This connects the opto's LED to ground and activates the circuit. Simple contact switches can do this and active switches with NPN type circuits can also work. [Here is a good guide to using and debugging switches with Grbl_ESP32](https://github.com/bdring/Grbl_Esp32/wiki/Help-with-Switch-Problems).

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/07/opto_section.png" width="400">

### Simple 2 Wire Contact switches

Connect one wire to ground and one to signal.

### 3 Wire Switches

3 wire switches are common with DIY 3D printers. They are low cost and easy to wire. The 3 wires are +, gnd, and signal. The + and ground allow the switch to have an LED to indicate the state. Many are wired with a red (+), black (gnd), white (signal) color scheme. This is how they are hooked up.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/07/20200714_092102-scaled.jpg" width="400">
  
### Proximity Switches

Proximity switches must be 3 wire 5V NPN type switches. Most are NPN types, but most are higher voltage with a range of 6V-30V. This module can only provide 5V. Most use the standard Blue (0V), Brown (+) and Black (Signal) wire colors. See the image for the wiring. (Twidec p/n LJ8A3-2-Z/BX-5V)

If you need a higher voltage, you need to supply that yourself. Just wire the positive side of that power supply to the sensor and connect the negative side to the input module ground terminal (center pin) along with the sensor's ground pin.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/07/20200714_091327-scaled.jpg" width="400">

### How terminal blocks map to the I/O numbers.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/08/switch_nums.png" width="400">

### Simple 2 Wire Switches

Simple 2 wire mechanical switches connect to the signal and ground pins as shown below. It does not matter which wire goes to either terminal. This will work for normally open and normally closed switches. You simply need to change the [active state attribute](http://wiki.fluidnc.com/en/config/config_IO#input-pin-attributes) if the switch is reporting as active when it is not (:high or :low).

<img src="https://github.com/bdring/6-Pack_CNC_Controller/wiki/images/simple_switch_wiring.jpg" width="400">

### Example Machine Definitions

This module can be used on these CNC I/O Module Socket numbers 
- #1,#2,#3,& #4 on the 6 Pack controller
- #1 & #2 on the 6 Pack Controller for external drivers.

**Note:** Socket #2 uses GPIO_NUM_2 for the first channel. [GPIO_NUM_2 must be either left unconnected/floating, or driven Low, in order to enter the serial bootloader](https://github.com/espressif/esptool/wiki/ESP32-Boot-Mode-Selection). If you are having trouble loading a program and you have this module installed in module socket #2, you must either remove the module or change the state of the switch on the first channel. You can also upload firmware via WiFi or remove the ESP32 from the main board during programming

# Examples

## FluidNC Config

- 6 Pack (add :low for N.C. switches)
  - Socket #1
    - gpio.33
    - gpio.32
    - gpio.35
    - gpio.34
  - Socket #2
    - gpio.2
    - gpio.25
    - gpio.39
    - gpio.36
  - Socket #3
    - gpio.26
    - gpio.4
    - gpio.16
    - gpio.27
  - Socket #4
    - gpio.14
    - gpio.13
    - gpio.15
    - gpio.12
  - Socket #5 (output only, cannot be used for this module) 

- 6 Pack External Driver Version (add :low for N.O. switches)
  - Socket #1
    - gpio.26
    - gpio.4
    - gpio.16
    - gpio.27
  - Socket #2
    - gpio.14
    - gpio.13
    - gpio.15
    - gpio.12
  - Socket #3 (output only, cannot be used for this module) 


### Source Files 
[Github Repo](https://github.com/bdring/6-Pack_CNC_Controller/tree/master/CNC_IO_Modules/4x_Opto_Input).


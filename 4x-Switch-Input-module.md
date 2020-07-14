<img src="https://github.com/bdring/6-Pack_CNC_Controller/blob/master/images/20200711_131716.jpg" width="400">

This module is designed to be very robust against noise and voltage spikes on (4) switch inputs. The signal enters through an optocoupler, goes  through a little filtering and then through a Schmitt trigger. It has 3 terminals per switch (Signal, 5V and Gnd). This can be used with basic 2 terminal switches, 3 wire reprap style switches, Many types of 3 wire optical vane type switches and 3 wire, 5v NPN proximity switches.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/07/switch_types.png" width="600">

### Overview

The switches connect to a fully isolated optocoupler. A simple switch completes the circuit from pin 1 to pin 2. This connects to optos LED to ground and activates the circuit. Simple contact switches can do this and active switches with NPN type circuits can also work.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/07/opto_section.png" width="400">

### Simple 2 Wire Contact switches

### 3 Wire Switches

### Proximity Switches

Proximity switches must be 3 wire 5V NPN type switches. Most are NPN types, but most are higher voltage with a range of 6V-30V. This module can only provide 5V. If you need to support higher voltage switches, please contact us. Most use the standard Blue (0V), Brown (+) and Black (Signal) wire colors. See the image for the wiring. (Twidec p/n LJ8A3-2-Z/BX-5V)

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/07/20200714_091327-scaled.jpg" width="400">


### Source Files 
[Github Repo](https://github.com/bdring/6-Pack_CNC_Controller/tree/master/CNC_IO_Modules/4x_Opto_Input).


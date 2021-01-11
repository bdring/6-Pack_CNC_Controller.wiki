# Welcome to the 6-Pack_CNC_Controller wiki!

<img src="https://user-images.githubusercontent.com/189677/93836185-74c27500-fc47-11ea-8bed-5d419974c196.jpg" width="600">

### Basic Setup

* [ESP32 and Power Supply](https://github.com/bdring/6-Pack_CNC_Controller/wiki/Setup)
* [Jumpers](https://github.com/bdring/6-Pack_CNC_Controller/wiki/Stepper-Jumper-Motor-Setup)
* [Example Machine Definitions](https://github.com/bdring/6-Pack_CNC_Controller/blob/master/machine_defs/6_pack_trinamic_5160_XXYYZ_input1_relay3_V1.h) (will add more as they are created for people)

### Motor Drivers

* [Standard Stepper Motor Plugin Drivers](https://github.com/bdring/6-Pack_CNC_Controller/wiki/Standard-StepStick-Driver-Modules)
* [Trinamic SPI Stepper Drivers](https://github.com/bdring/6-Pack_CNC_Controller/wiki/Trinamic-SPI-Driver)
* [External Drivers](https://github.com/bdring/6-Pack_CNC_Controller/wiki/Using-External-Stepper-Drivers)
* UART type motors like TMC2209 are not supported yet. The TMC2209 can be used in StepStick mode, called SilentStepStick. The UART is not used, so you are forced into 16x microstepping and SpreadCycle (not silent) mode. Set jumper like StepStick drivers. 


### CNC I/O Modules

* Design
  * [Design Spec](https://github.com/bdring/6-Pack_CNC_Controller/wiki/CNC-Module-Definition)
  * [I/O Pin Map for all 6 Pack Sockets](https://github.com/bdring/6-Pack_CNC_Controller/wiki/Socket-Pin-Number-Mapping)
* Existing Modules
  * [List of Existing CNC I/O Modules](https://github.com/bdring/6-Pack_CNC_Controller/wiki/CNC-I-O-Module-List)

### Programming The Firmware
 - [See the firmware wiki](https://github.com/bdring/Grbl_Esp32/wiki)
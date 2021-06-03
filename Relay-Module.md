<img src="https://user-images.githubusercontent.com/189677/93836374-2d88b400-fc48-11ea-8ecd-c18c63e64a02.jpg" width="600">

This is a high current AC/DC relay. There is an LED to indicate its state. There is a 3 position terminal block to access all pins of the relay.

- [The source files are here.](https://github.com/bdring/6-Pack_CNC_Controller/tree/master/CNC_IO_Modules/Relay) 
- [Schematic](https://github.com/bdring/6-Pack_CNC_Controller/blob/master/CNC_IO_Modules/Relay/V1p0/CNC_Module_Relay_V1p0.pdf)

### Machine Definition Examples

```C++
// Relay module as spindle on CNC I/O Module socket #2
// https://github.com/bdring/6-Pack_CNC_Controller/wiki/Relay-Module
#define SPINDLE_TYPE            SpindleType::RELAY // default, check actual $Spindle/Type Setting
#define SPINDLE_OUTPUT_PIN      GPIO_NUM_2 // relay as spindle on module socket #2
```

```C++
// Relay module as spindle on CNC I/O Module socket #3
// https://github.com/bdring/6-Pack_CNC_Controller/wiki/Relay-Module
#define SPINDLE_TYPE            SpindleType::RELAY // default, check actual $Spindle/Type Setting
#define SPINDLE_OUTPUT_PIN      GPIO_NUM_26 // relay as spindle on module socket #3
```

```C++
// https://github.com/bdring/6-Pack_CNC_Controller/wiki/Relay-Module
// Relay module as Mist on CNC I/O Module socket #3
#define COOLANT_MIST_PIN  GPIO_NUM_26 // Relay for Mist on module socket #3
```

```C++
// https://github.com/bdring/6-Pack_CNC_Controller/wiki/Relay-Module
// Relay module as Mist on CNC I/O Module socket #4
#define COOLANT_MIST_PIN  GPIO_NUM_14 // Relay for Mist on module socket #4
```
```C++
// https://github.com/bdring/6-Pack_CNC_Controller/wiki/Relay-Module
// Relay module as Mist on CNC I/O Module socket #5
#define COOLANT_MIST_PIN       I2SO(24) // Relay for Mist on module socket #5
```


This module has (4) medium current MOSFETS. It is designed to control things like small solenoids and solenoid operated valves. Each MOSFET is rated to over 10A, but it the input power terminal block is only rated to about 8A. The MOSFET are safe to use with inductive loads. Each circuit have an LED indicator to show when it is activated.
<img src="https://user-images.githubusercontent.com/189677/92537133-fefaea00-f200-11ea-8a42-2a3099175c06.jpg" width="400">


The central (2) terminal block is used for the power. The plug in mate can be oriented so the wires come in the top or either side. There are + and - terminals for each load.

Here is an example using Module Socket #3.
```C++
// Example Quad MOSFET module in socket #3
#define COOLANT_MIST_PIN      GPIO_NUM_26  // 1st channel
#define COOLANT_FLOOD_PIN      GPIO_NUM_4   // 2nd channel
```

Here is an example using Module Socket #5. Note: Socket #5 uses shift register pins and currently PWM is not supported on those pins
**Note:** The shift registers can start in an random state for about a second at turn on. Looking for a solution to this. 

```C++
//Example Quad MOSFET module on socket #5
#define COOLANT_MIST_PIN      I2SO(24) // No PWM
#define COOLANT_FLOOD_PIN      I2SO(25)
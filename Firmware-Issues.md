* ~~Need better way to handle individual stepper enable/disable signals~~
  * Added `motors_set_disable(bool disable)` to handle on/off of all motors. This can be easily change to individual motors when settings are merged in.
* ~~Need to add I2S CS (Chip Select) to Trinamic Library~~
  * ~~Idea 1. Have TMCStepper add to TMC_Platforms.h~~
  * ~~Idea 2. Implement a pin class with a digitalWrite overload.~~
* ~~Add I2S outputs to things like coolant, spindle enable, spindle direction, etc.~~
  * ~~Done~~

All critical firmware issues are complete. Working on possible enhancements
* Speed up SPI to drivers. There is a currently a 12ms delay that can be eliminated if we use the I2S in a different mode.  
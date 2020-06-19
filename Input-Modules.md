The spindle modules concept works great. I am thinking about using the concept for inputs like limit switches and probe. This would allow input circuitry to match the needs of the machine. A lot of our support deals with input problems. 

The current thought is to have 4 inputs per module. This would allow them to be used on small machines as well as larger multi-axis machines. One thought is to have them interchangeable with the spindle modules if GPIO were used.

Here are some possible modules

* Opto Isolator: Opto isolators to prevent noise and voltage spikes from getting to the ESP32
* 3 Wire Switches: For use with proximity switches and optical type switches
* R/C Filter + Schmitt trigger for filtering and hysteresis.
* Custom connectors as required by machine.

![](http://www.buildlog.net/blog/wp-content/uploads/2020/05/rwb_sw.png)

![](http://www.buildlog.net/blog/wp-content/uploads/2020/06/prox.jpeg)

![](http://www.buildlog.net/blog/wp-content/uploads/2020/06/Optocoupler.png)
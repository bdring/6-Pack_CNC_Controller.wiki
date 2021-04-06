### 6 Pack Expansion Connector

<img src="https://github.com/bdring/6-Pack_CNC_Controller/blob/main/images/6_pack_expansion.jpg" width="260">

Version 1.8 added an expansion connector. This connector makes a little more I/O accessible.

Each of the 5 sockets sockets has (4) primary I/O pins and (4) pins that are common to all sockets. Module socket #4 uses the same I/O for primary and common pin positions. The ESP32 has limited I/O so there will always be trade offs on how you use them. I spent a lot of time determining the positions of these pins. After shipping 100s of configured units, I still believe the choices were about as good as they could be.

If you use a module that does not use all of the pins, you end leaving a few pins unused. The Relay module is a good example. It only uses (1) of the (4) I/O pins on the socket. To help mitigate this a little, an I/O expansion connector was added. This has no official use yet, but could provide the power user some options.

The connector brings out the (4) common pins as well as (4) new I2S, output only, pins. You can take advantage of some of the common pins by placing the module with the fewest I/O, like a relay in socket #4. This will allow you to use the remaining ones.

<img src="https://github.com/bdring/6-Pack_CNC_Controller/blob/main/images/expansion_port_pinout.png" width="600">
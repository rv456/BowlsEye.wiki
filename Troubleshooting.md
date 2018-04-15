This is where we will detail the troubleshooting of the problems we have encountered. There were a lot. There still is.

# Hardware

The PCB design incorporates multiple 'power enable' pads which will allow the subsystems to be powered in isolation, more details are provided on the PCB page. This should aid in troubleshooting the construction of the PCB. Care should be taken to ensure the diodes are connected properly to the motor driver module as fast switching of the inductive load without diode protection whilst connected to the Raspberry Pi GPIO may cause irreparable damage to the Pi. When encountering any hardware issues be sure to carefully consult the datasheets within the [resources](https://github.com/rv456/BowlsEye/tree/master/Resources) folder.
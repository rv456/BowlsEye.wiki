# HELLO

Welcome to the BowlsEye wiki! This wiki will provide technical information concerning the design and construction of the BowlsEye system, allowing you to replicate it at home. This project has been designed for use with a RaspberryPi Zero running Raspbian 9 Squeeze with a Python GUI for user control (Linux recommended). A complete bill-of-materials for construction of the PCB and CAD design for the system housing is available through the GitHub page. We hope this system will be useful for settling any distance-related arguments at a bowling club near you with a minimum of violence.

## SYSTEM OVERVIEW

(insert data flow diagram here)

The BowlsEye system determines the distance from the face of an ultrasonic transducer to an object using a time of flight calculation for multiple points within 360o of rotation. The transducer is excited using an 8-cycle 40kHz square wave generated directly from the Raspberry Pi GPIO. The echo signal is then recorded at a user-defined sampling rate (500k-1MHz) via SPI communication protocol with an (INSERT ADC MODEL HERE). These communication signals are generated using the pigpio C library available here (http://abyz.me.uk/rpi/pigpio/). EXPLAIN THRESHOLDING. Once the distance to an object has been determined the motor increments a user-defined step and the measurement is repeated.

The distance-to-object measurement and associated angle is transmitted for display on the GUI via bluetooth. This is achieved on the Raspberry Pi using the Bluez C library and within the GUI using the PyBluez library. Once this data is received it is displayed within the GUI window. This also the user to save any measurement results once they have been obtained.  

PCB/CAD


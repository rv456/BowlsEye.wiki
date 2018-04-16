The hardware portion of the BowlsEye system features three PCBs - one main board, or shield, that plugs into the Raspberry Pi, and two smaller boards which connect to the transducers and attach to the motor - a housing for the Raspberry Pi and a stand for the motor sub-system align over the Jack.

# PCB Design
----------------------

The PCB designs for the system were done using the open source schematic capture and PCB design software [KiCad](http://kicad-pcb.org/), which is developed by Cern.  The repository features two [PCB designs](https://github.com/rv456/BowlsEye/tree/master/KiCad/Shield), however only Proto1 has been fully tested, with the results of these tests resulting in the improved design implemented in Proto2.  The design folders also contain a bill of materials, which was made with the use of [Kifields](https://xesscorp.github.io/KiField/docs/_build/singlehtml/index.html).

The layouts of the two PCB versions are shown below.

![Alternative Text](https://github.com/rv456/BowlsEye/blob/master/Resources/Misc/Proto1Brd.png)

![Alternative Text](https://github.com/rv456/BowlsEye/blob/master/Resources/Misc/Proto2Brd.png)

# Power Requirements
---------------------------

To avoid any issues when powering the Raspberry Pi and motor driving modules, a separate portable 5V USB power bank is used to power the Pi, and a 11.1V 2000mAh rechargeable LiPo battery powers the external circuitry.  This ensures that the power for the Raspberry Pi is completely isolated from any external factors.     

# Housing
----------------------------

## Jack Stand

CAD files are included in the GIT for construction of a mount for the motor/transducer setup. This is designed to fit exactly over the jack, ensuring that even when the bowl is within touching distance the sensor will be able to perform effective imaging. This is formatted for use with AutoCad Fusion3D software, which is cloud-based and free-to-use. You may create an account and find more information [here](https://www.autodesk.com/products/fusion-360/overview). The structure of the stand consists of one base platform in which to house the motor and four legs with pegs for connection. Diagrams may be seen below (all units in mm).

Base:
![Alternative Text](https://github.com/rv456/BowlsEye/blob/master/CAD/base.png)

Leg:
![Alternative Text](https://github.com/rv456/BowlsEye/blob/master/CAD/leg.png)

Assembled:
![Alternative Text](https://github.com/rv456/BowlsEye/blob/master/CAD/assembly.png)


## RPi Housing
---------------------------

To house the Raspberry Pi and its PCB shield, an [off the shelf enclosure](https://uk.rs-online.com/web/p/general-purpose-enclosures/7720966/?searchTerm=772-0966&relevancy-data=636F3D3126696E3D4931384E525353746F636B4E756D626572266C753D656E266D6D3D6D61746368616C6C26706D3D5E285C647B362C377D5B4161426250705D297C285C647B337D5B5C732D2F255C2E2C5D5C647B332C347D5B4161426250705D3F292426706F3D3126736E3D592673743D52535F53544F434B5F4E554D4245522677633D4E4F4E45267573743D3737322D30393636267374613D3737323039363626) was used.  Holes were drilled into this enclosure to allow for the main power on/off switch, LED indicators and connections to the motor module to be easily accessible.  

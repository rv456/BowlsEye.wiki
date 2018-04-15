# Ultrasound Based Distance Measurement
-----------------------------------------
The BowlsEye system uses ultrasonic waves in order to determine what is the closest bowl to the jack. A pair of MA40S4S transducers are excited directly from the Raspberry Pi. The time to receive an echo signal on the receiving MA40S4R transducers is then measured. The total distance to the object producing the reflection is then calculated as:

> distance = (speed of sound in air * time for reflection)/2



## Excitation signal
-----------------------
![Alternative Text](https://github.com/rv456/BowlsEye/blob/master/Results/F0002TEK.JPG)

An 8-cycle 40kHz square was used to excite the trans


## Reflected signal
-----------------------
![Alternative Text](https://github.com/rv456/BowlsEye/blob/master/Results/F0001TEK.JPG)
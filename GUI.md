# Overview 

The GUI for the BowlsEye system has been designed using Python. In order to run the program you must also have the PyQt, Time and PyBluez libraries installed. 

## Operation

1. From terminal run `python3 main.py`
2. Perform a scan using the 'Device Search' button and select the appropriate device from the drop-down menu below
3. Establish a Bluetooth link with the Raspberry Pi using the 'Connect' button
4. Ensure the scanning parameters are set as required
5. Press 'Start Scan' and the BowlsEye should begin to move!
6. The circular display will update as the distances are measured
7. Once the scan is complete clicking on a point on the display will show the measure distance and angle in the dialog boxes below
8. If required scan data may be written to disc by pressing 'Save'
9. To perform another scan press 'Start Scan'

## Structure

The GUI program consists of a set of PyQt objects with customised methods. When run the graphic display is initialised, which will show the widgets for Bluetooth connection, user input and data display. 'Device Search' will intialise a thread to scan the area for Bluetooth devices which will then be passed to a QComboBox object. 'Connect' will start a thread creating a Bluetooth client to begin sending data to the Raspberry Pi at the selected Bluetooth address, which will close after successful completion. This thread will automatically attempt to connect for a maximum of 10 times before ending the thread with an unsuccessful connection. Succesful connection will initiate a thread which creates a Bluetooth client and begin listening for received data.  

Once data is received it will be parsed into the appropriate buffers and the circular data display will be updated immediately to show the reflection data at the correct distance and angle from the centre of the circle. The circular data display window will maintain a consistently square aspect ratio for proper display. The latency between reception of Bluetooth data and GUI display is neglible.
 

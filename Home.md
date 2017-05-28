## Welcome to the pima wiki!

Pima is a mobile based air quality monitoring application.\
Pima is made up three subsystems:

* ### The Android Mobile application\
This is the user facing part of the system with a simple to use interface.
* ### The IOT component
The IOT component has a Realtime data streaming service that reads data from the MQ3 sensor using the Arduino Uno development board is then sent to the Rasberry Pi through the serial port that streams  it to the Django Socket server.
* ### The Django Socket server
This Django serve reads the data stream from the IOT device and sends it to the mobile application.



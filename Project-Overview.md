The goal for our project is to learn how to use beagle bone to interact with sensors and communications between two BeagleBone Black Rev C development boards. The project implements asynchronous interrupts between the sensors and the BeagleBones.  This will be generated from the sensors when new data is ready.  The slave BeagleBone will receive this interrupt, process the incoming data, and send the data to the master BeagleBone.  The master Beaglebone will then display the data to the user through LEDs.

### Block Diagram
![Hardware Block Diagram](https://github.com/cu-ecen-aeld/final-project-dazong-chen/blob/main/Images/Hardware%20Block%20Diagram.jpg)

### Implementation Progress
|Date| Progress|
| ---------------- | --------------- |
|10.31.2021|the general system outline and design is being worked out. Github repositories have been created and project wiki pages have been created.|
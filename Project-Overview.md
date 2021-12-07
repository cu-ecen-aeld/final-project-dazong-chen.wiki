The goal for our project is to learn how to use beagle bone to interact with sensors and communications between two BeagleBone Black Rev C development boards. The project implements asynchronous interrupts between the sensors and the BeagleBones.  This will be generated from the sensors when new data is ready.  The slave BeagleBone will receive this interrupt, process the incoming data, and send the data to the master BeagleBone.  The master Beaglebone will then display the data to the user through LEDs.

### Block Diagram
![Hardware Block Diagram](https://github.com/cu-ecen-aeld/final-project-dazong-chen/blob/master/Images/Hardware%20Block%20Diagram.jpg)

### Implementation Progress
|Date| Progress|
| ---------------- | --------------- |
|10.31.2021|the general system outline and design is being worked out. Github repositories have been created and project wiki pages have been created.|
|11.09.2021|Beaglebone boots with buildroot successfully, buildroot ver 2021.08.1|
|11.16.2021|Made I2C patch file for Beaglebone Device Tree, using git format-patch -1|
|11.23.2021|server Beaglebone gets temperature data from temperature sensor through I2C bus|
|11.30.2021|server Beaglebone sends data to client beaglebone|
### Target Build System
We will be using Buildroot to deploy onto our BeagleBone Black Rev C development boards.  The specific version of Buildroot will be specified once development begins.

### Hardware Platform
Our project will utilize the BeagleBone Black Rev C with an onboard micro HDMI port, 512MB of DDR3L DRAM, 4GB onboard flash memory, and an AM3358 processor at 1GHz.  A custom Linux Buildroot image will be loaded onto a micro SD card based off of the Assignment 5 repository from the AESD course.

#### Hardware Schematic
![BBB Master Hardware Schematic](https://github.com/cu-ecen-aeld/final-project-dazong-chen/blob/master/Images/BBB_Master_Schematic.png)\
![BBB Slave Hardware Schematic](https://github.com/cu-ecen-aeld/final-project-dazong-chen/blob/master/Images/BBB_Slave_Schematic_V2.png)

### Hardware
2x Beaglebone Black\
HTU21DF Temp & Humidity sensor\
RGB LEDs

### Open Source Projects Used
We plan on using the [BeagleBone Black device tree open source project](https://github.com/derekmolloy/boneDeviceTree)\
While not an open source project, an [I2C tutorial](https://www.teachmemicro.com/beaglebone-black-mpu6050-i2c-tutorial-part-2/) will be utilized as reference\
For TCP/IP communication, we decide to use client and server source code from [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/html/#socketman)

### Previously Discussed Content
We are going to utilize the lecture material from the AESD course, specifically the content on configuring and deploying Buildroot systems. 

### New Content
The project implements asynchronous interrupts between the sensors and the BeagleBones.  This will be generated from the sensors when new data is ready.  The slave BeagleBone will receive this interrupt, process the incoming data, and send the data to the master BeagleBone.  The master BeagleBone will then receive the data from the slave BeagleBone through I2C and then display the corresponding results to the user through LEDs
### Shared Material
N/A

### Source Code Organization
The Buildroot repository will be located at: [buildroot](https://github.com/cu-ecen-aeld/final-project-dazong-chen/tree/master/final_buildroot)\
The application server code will be located at: [server](https://github.com/cu-ecen-aeld/final-project-dazong-chen/tree/master/final_application)\
The application client code will be located at: [client**ADD REPO LINK**]()

### Group Overview
Chris Choi - co-leading firmware development, leading master implementation\
Dazong Chen - co-leading firmware development, leading slave implementation

### Schedule Page
[Milestone](https://github.com/cu-ecen-aeld/final-project-dazong-chen/wiki/Project-Milestone)

### Student Demo Videos
Will be added upon completion of the project.

### Future Work
To be determined....

### Scope change of the project
Originally on the server side we would like to have a gesture sensor too, which detects the swipe status and client side will blink a LED according to direction. Since the the gesture sensor was broken during trip, we removed it from our project


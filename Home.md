![asdasd](https://github.com/dkoguciuk/bullet_hardware/blob/master/%5B3D%5D%20model/Render0.jpg)

# Introduction

This is the project of a six-legged walking robot Bullet named after [bullet ant](http://en.wikipedia.org/wiki/Paraponera_clavata). The project consists of three repositories:
* [bullet_hardware](http://github.com/dkoguciuk/bullet_hardware) - containing 3D model of the robot done with SolidWorks and schematic and layout of PCB boards done with Eagle Software,
* [bullet_firmware](https://github.com/dkoguciuk/bullet_firmware) - containing a low-level program for STM microprocessor written for one of the PCB boards done with CooCox tool,
* [bullet_software](https://github.com/dkoguciuk/bullet_software) - containing a high-level software for onboard RaspberryPi board done with ROS Framework.

# Hardware

### Chassis

Robot design was based on the following assumptions:
* aluminum chassis
* six legs with 3 degrees of freedom each
* up to 2 kg of payload
* tactile sensor on the end of each leg to detect contact with the ground (******not implemented yet******)

### Electronics

The idea from the very beginning was to allow the robot to be an independent agent, so the onboard computer with Linux operating system was absolutely necessary. We choose RaspberryPi because of its popularity (and a price of course). To provide sensors and actuators handling in real-time we need an additional piece of hardware with microcontroller onboard. One can choose embedded Linux with real-time support but we consider this much complex solution. If anyone would be interested, please let me know, I'll post more details.

# Firmware

A big part of a robot is a program on low-level robot driver (STM board). We've elaborated our own communication protocol between STMBoard and RPi using SPI. We've also coded a library for convenient usage of Dynamixel servos type AX12A. The program is strongly optimized to allow the best performance possible bumping the communication frequency between STMBoard and RPi to 100Hz.

# Software

The software is written mostly in C++ using ROS framework. It is dedicated to RaspberryPi board, but one can launch some modules from the PC as well. The software is divided into the following modules:
* ******bullet_core****** - just some simple help methods used in other modules
* ******bullet_description****** - module containing the URDF description of the robot and ROS-launches to load it and display in RViz
* ******[[bullet_driver]]****** - module implementing communication with STMBoard using SPI
* ******[[bullet_gait]]****** - module implementing different types of walking styles
* ******[[bullet_kinematics]]****** - module implementing kinematics of the robot (simple and inverted)
* ******[[bullet_simulator]]****** - module allowing to simulate Bullet robot using gazebo
* ******[[bullet_teleop]]****** - module allowing to control robot with Xbox controller

# Usage

You can run hand control of the Bullet robot in gazebo simultor with the following:

```roslaunch bullet_simulator bullet_simulator.launch```  
```roslaunch bullet_kinematics bullet_kinematics.launch```  
```roslaunch bullet_gait bullet_gait.launch```  
```roslaunch bullet_teleop bullet_teleop.launch```

# Contributors

* Daniel Koguciuk [[WEB](http://wutrobotics.mchtr.pw.edu.pl), [LinkedIn](http://www.linkedin.com/in/danielkoguciuk/)]
* Jakub Szlendak [[LinkedIn](http://www.linkedin.com/in/jakub-szlendak-483127b6)]
* Tomasz Wróbel [TBA]
* Michał Sasim [[LinkedIn](http://www.linkedin.com/in/michał-sasim-51b35877)]
* Dariusz Napłoszek [[LinkedIn](http://www.linkedin.com/in/dariusz-napłoszek-012a0a95)]

# Institutions involved

* [WUTRobotics Research Group](http://wutrobotics.mchtr.pw.edu.pl)
* [Robomatic Scientific Society](http://robomatic.org/)  

# License

"THE BEER-WARE LICENSE" (Revision 42):  
Above listed contributors are authors of the repositories. As long as you retain this notice you can do whatever you want with this stuff. If we meet some day, and you think this stuff is worth it, you can buy us a beer in return.

# Real image

We have only this one for now :smile:
![Bullet](https://bytebucket.org/wutrobotics/thesis_bullet_androidapp/raw/e7a709859b5b9de6e7b0cfbc33960949f7486be0/Thesis/img/uklady_wspolrzednych.jpg)

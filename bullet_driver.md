# Introduction

This is the bullet_driver module site. This is the only module, which **HAS** to be launched on RaspberryPi board because it uses SPI bus.

# ROS API

## **configure_servo_id_br**

This node is used to configure ID and/or BAUDRATE of the servo. **There should be only one servo connected to the STM board!**

## **configure_servo**

This node is used to configure all EEPROM parameters of specified Dynamixel servo (except ID and BAUDRATE which are configured with **configure_servo_id_br** node). Simply connect to the servo and change what you need.

## **connect_to_servo**

This node is used to configure all RAM parameters of specified Dynamixel servo, for example, current position and so on. Simply connect to the servo and play with it.

## **bullet_driver**

This node is used as a low-level driver of the robot. It communicates with the STMBoard 100 times a second, exchanging sensor reading and writing servo positions and loads.

1. ### Subscribed Topics  

    _joint_goals_ (std_msgs::Float32MultiArray) - goal position of all 18 servos

1. ### Published Topics  

    _joint_states_ - (std_msgs::Float32MultiArray) - current position of all 18 servos

1. ### Parameters  

    _~float_angles_ (bool, default: true) - publish and subscribe positions in radians or in ints with resolution of 1024 ticks* 

1. ### Launches  

    _bullet_driver.launch_
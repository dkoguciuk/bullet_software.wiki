# Introduction

This is the bullet_teleop module site. The module allows controlling the robot with Xbox controller.

# ROS API

## bullet_teleop

This is the main program in this module implementing the basic functionality of controlling the robot.

1. ### Subscribed Topics  

    _joy_ (sensor_msgs/Joy) - the joy message

1. ### Published Topics  

    _teleop/body_relative_ (geometry_msgs::Twist) - the new pose change of the robot  
    _teleop/body_position_ (geometry_msgs::Vector3) - position of the robot's body  
    _teleop/body_orientation_ (geometry_msgs::Vector3) - orientation of the robot's body  

1. ### Launches  

    _bullet_teleop.launch_

# Usage

`roslaunch bullet_teleop bullet_teleop.launch`

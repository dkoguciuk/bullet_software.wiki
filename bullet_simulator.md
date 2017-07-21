# Introduction

This is the bullet_simulator module site with Bullet robot configured in gazebo environment.

# ROS API

## bullet_kinematics_translator

This node is used to translate the output from the bullet_kinematics module into the ros_control format.

1. ### Subscribed Topics  

    _joint_goals_ (std_msgs::Float32MultiArray) - goal position of all 18 servos (output from the bullet_kinematics module)

2. ### Published Topics  

    _leg_X_Y_ctrl/command_ (std_msgs::Float64) - goal position of every Yth joint of Xth leg (intput of the ros_controller)

3. ### Launches  

    _bullet_simulator.launch_

# Usage

    roslaunch bullet_simulator bullet_simulator.launch
# Introduction

This is the bullet_gait module site. The module implements different types of walking styles.

# ROS API

## gait_generator

This is the main program in this module implementing the basic functionality of the robot walking.

1. ### Subscribed Topics  

    _teleop/body_relative_ (geometry_msgs::Twist) - the requested relative pose change of the robot  
    _teleop/body_position_ (geometry_msgs::Twist) - TBA  
    _teleop/body_orientation_ (geometry_msgs::Twist) - TBA  

1. ### Published Topics  

    _joint_goals_ (bullet_kinematics::RobotPose) - the calculated pose of the robot

1. ### Services  

    _stand_up_ - TBA  
    _lay_down_ - TBA  

1. ### Parameters  

    _gait/body_heigth_ - TBA  
    _gait/step_heigth_ - TBA  
    _gait/step_period_ - TBA  
    _gait/leg_tip_pos_r_ - TBA  
    _gait/generation/tp_ - TBA  

1. ### Launches  

    _bullet_gait.launch_

# Usage

`roslaunch bullet_gait bullet_gait.launch`

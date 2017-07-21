# Introduction

This is the bullet_kinematics module site. The module implements kinematics of the robot (simple and inverted).

# ROS API

## kinematics_solver

This is the main program in this module implementing the basic functionality of robot kinematics.

1. ### Subscribed Topics  

    _robot_pose_ (bullet_kinematics::RobotPose) - the requested pose of the robot for which the position of all joints will be calculated

1. ### Published Topics  

    _joint_goals_ (std_msgs::Float32MultiArray) - the calculated goal position of all joints

1. ### Services  

    _solve_fwd_ - TBA  
    _zero_joints_ - TBA  
    _convert_frame_ - TBA  

1. ### Parameters  

    _kinematics_description/leg_segment_lenghts_ - TBA  
    _kinematics_description/leg_x_pos_in_root_frame_ - TBA  
    _kinematics_description/leg_y_pos_in_root_frame_ - TBA  
    _kinematics_description/leg_angle_in_root_frame_ - TBA  

1. ### Launches  

    _bullet_kinematics.launch_

# Usage

`roslaunch bullet_kinematics bullet_kinematics.launch`

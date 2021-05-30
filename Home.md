# Welcome to the explorer_turtle wiki!

This repository contains the implementation of an Extended Kalman Filter for localization and a grid map.

## Instalation

### Get ground truth pose data in ROS Gazebo

We need to add the code below to the URDF model of the robot to get ground truth pose data

```
<gazebo>
  <plugin name="p3d_base_controller" filename="libgazebo_ros_p3d.so">
    <alwaysOn>true</alwaysOn>
    <updateRate>50.0</updateRate>
    <bodyName>base_link</bodyName>
    <topicName>ground_truth/state</topicName>
    <gaussianNoise>0.01</gaussianNoise>
    <frameName>world</frameName>
    <xyzOffset>0 0 0</xyzOffset>
    <rpyOffset>0 0 0</rpyOffset>
  </plugin>
</gazebo>
```
## Dataset

We created a dataset through the ROSBAG of the topics:

1. Odometry
2. Ground Truth Pose
3. Camera
4. Scan Laser

### How run

On terminal run the following command

```

```
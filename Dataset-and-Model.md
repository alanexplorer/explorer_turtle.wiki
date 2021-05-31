# Dataset

We created a dataset through the ROSBAG of the topics:

1. /odom (Odometry)
2. /ground_truth/state (Ground Truth Pose)
3. /explorer/marker (id, range and beam landmark)
4. /scan (Scan Laser)
5. /amcl_pose (compare with AMCL)
6. /explorer/pose_filtered

### How run

On terminal run the following command

```
rosbag play name --clock

```
### To record the new rosbag

```
> rosbag record /odom /ground_truth/state /explorer/marker /scan /amcl_pose /explorer/pose_filtered
```
# Gazebo Model


# Image Processing and AprilTag Recognition 

After workspace setup:

```
roslaunch optical_swarm sandwich.launch
```

In a new terminal window:
```
ROS_NAMESPACE=/robot0/sandwich_0/sensors/cameras/front_right_camera/ rosrun image_proc image_proc 
```
In a new terminal window:
```
rosrun rqt_image_view rqt_image_view
```

From the dropdown menu, select /robot0/sandwich_0/sensors/cameras/front_right_camera/image_rect. You should see:

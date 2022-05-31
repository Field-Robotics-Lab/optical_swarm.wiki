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
![image_rect](https://user-images.githubusercontent.com/91569874/171295133-c4afe6b9-c423-48bb-a0a1-3ef2b0e16c95.png)


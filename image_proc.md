# Image Processing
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

From the dropdown menu, select **/robot0/sandwich_0/sensors/cameras/front_right_camera/image_rect**. You should see:
![image_rect](https://user-images.githubusercontent.com/91569874/171295133-c4afe6b9-c423-48bb-a0a1-3ef2b0e16c95.png)

# AprilTag Recognition

With the above still running, in a new terminal window:
```
roslaunch optical_swarm continuous_detection.launch
```
Note: the launch file is currently configured to run tag detection only for **/robot0/sandwich_0/sensors/cameras/front_right_camera**

In a new terminal window:
```
rostopic echo tag_detections
```
This will print the tag detection information in the terminal window. If no tags are in frame, **detections[]** will be empty:
![no_tags](https://user-images.githubusercontent.com/91569874/171298359-34403e80-9e52-4ee8-a320-5a91b282b2e1.png)

If there are tags in the frame, **detections[]** will contain pose information:

![yes_tags](https://user-images.githubusercontent.com/91569874/171298406-c8c86139-7d2c-4619-9759-c5a962f4ed47.png)

Tag detections can be visualized by selecting **/tag_detections_image** in the **rqt_image_view** gui. In the image below, both tag **#1** and **#4** are being detected:

![detect](https://user-images.githubusercontent.com/91569874/171298613-3aeb7c94-31cf-4865-86b0-40c866d5befa.png)


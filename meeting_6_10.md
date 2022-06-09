Workspace setup for meeting 10 Jun

 

```
cd ~/sandwich_ws/src/optical_swarm
git pull origin main
source ~/sandwich_ws/devel_isolated/setup.bash
roslaunch optical_swarm sandwich.launch
```
In a new terminal window:
```
roslaunch optical_swarm continuous_detection.launch
```
Note: the launch file is currently configured to run tag detection only for **/robot0/sandwich_0/sensors/cameras/front_right_camera**

In a new terminal window:
```
rostopic echo tag_detections
```
In matlab, run **april_tracking.m**. The boat on the right, sandwich_0, should begin to move forward when the aprilcube comes into view. I need to investigate the orientation further, as the boat does not turn towards the target as intended.
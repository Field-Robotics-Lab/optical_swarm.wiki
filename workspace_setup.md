## Docker Option

If you use the [dockwater](https://github.com/Field-Robotics-Lab/dockwater) project to generate a docker development image, use the `ooswarm-dev` branch which extends `main` with specific dependencies for this project.

```
./build.bash oswarm
./run.bash dockwater:oswarm
```


## Setup Workspace

Make workspace
```
mkdir -p sandwich_ws/src
```

Clone the optical_swarm repo
```
cd sandwich_ws/src
git clone git@github.com:Field-Robotics-Lab/optical_swarm.git
```

Use [vcstool](http://wiki.ros.org/vcstool) to clone the source dependencies. (If not already installed - follow [these instructions](http://wiki.ros.org/vcstool). )
```
vcs import --input optical_swarm/repos/repos.yaml --skip-existing
```

## Build and Source

Note: the apriltag repo is not a catkin_package, so the catkin_make_isolated command is used. 
```
cd ~/sandwich_ws
catkin_make_isolated
source devel_isolated/setup.bash 
```


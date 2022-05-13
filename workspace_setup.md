# Workspace Setup

Make workspace
```
mkdir -p sandwich_ws/src
```

Clone the optical_swarm repo
```
cd sandwich_ws/src
git@github.com:Field-Robotics-Lab/optical_swarm.git
```

Use [vcstool](http://wiki.ros.org/vcstool) to clone the source dependencies:
```
vcs import --skip-existing optical_swarm/repos/repos.txt
```
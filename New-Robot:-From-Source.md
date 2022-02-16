# Build code from source
### Requirements
You will need [ROS Noetic](http://wiki.ros.org/noetic) to build the code. Additionally, you will need to install the following dependencies:
```
sudo apt install  python3-catkin-tools python3-rosdep python3-rosinstall python3-vcstool ros-noetic-tf2-sensor-msgs ros-noetic-twist-mux \
   ros-noetic-vision-msgs python3-yaml python3-pycryptodome python3-gnupg libsuitesparse-dev libv4l-dev libceres-dev \
   ros-noetic-random-numbers ros-noetic-mavros-msgs
```

### Cloning the repo
1. Create a folder for your work environment, and clone the repo inside
```
mkdir -p catkin_ws/src
cd catkin_ws/src
git clone git@github.com:KumarRobotics/kr_autonomous_flight.git
```
2. Get the dependencies

```
cd kr_autonomous_flight
vcs import < /path/to/kr_autonomous_flight/external.yaml
vcs pull
cd ../..
```

### Building
```
catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release
catkin build
```

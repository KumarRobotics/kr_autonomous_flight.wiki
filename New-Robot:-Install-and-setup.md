# **Setup the ground station**: 
On the ground station (a PC you use to send commands, waypoints, etc., to robot), set up the "client" module, you can either:

[Build from source](https://github.com/KumarRobotics/kr_autonomous_flight/wiki/Building-from-Source)

[Using docker](https://github.com/KumarRobotics/kr_autonomous_flight/wiki/Build-Using-Docker)


# **Setup the robot:**
## ** Step 1: Building and installing the autonomy stack**:

[Build from source](https://github.com/KumarRobotics/kr_autonomous_flight/wiki/Building-from-Source)

[Using docker](https://github.com/KumarRobotics/kr_autonomous_flight/wiki/Build-Using-Docker)



## ** Step 2: Building additional packages**
Go to your workspace source code folder:
```
cd ~/catkin_ws/src/kr_autonomous_flight
```

Remove the existing ouster_example that is cloned by external_all.yaml:

```
rm -r ouster_example
```

Import all extra dependencies:
```
vcs import < external_real_robot.yaml
vcs pull
cd ../..
```

Troubleshooting: 

1. If you run into `fmt` issues when building `ouster_decoder`, just comment out all the `fmt` related lines in the CMakeLists.txt of `ouster_decoder`.

2. For any other `fmt` or `absl` related issues, (re)install `fmt` ([here](https://fmt.dev/latest/usage.html)) or `abseil-cpp` ([here](https://github.com/abseil/abseil-cpp/blob/master/CMake/README.md)) but **remember to use**: `cmake .. -DCMAKE_POSITION_INDEPENDENT_CODE=TRUE`. Good explanation on this can be found [here](https://stackoverflow.com/questions/38296756/what-is-the-idiomatic-way-in-cmake-to-add-the-fpic-compiler-option) and [here](https://stackoverflow.com/questions/5311515/gcc-fpic-option).

3. Build your code again
```
catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release
catkin build
```




## **Important parameter files you should modify according to your purpose**:
`~/catkin_ws/src/kr_autonomous_flight/autonomy_core/control/control_launch/config/tracker_params_mp.yaml`

`~/catkin_ws/src/kr_autonomous_flight/autonomy_core/map_plan/map_plan_launch/config/mapper.yaml`

`~/catkin_ws/src/kr_autonomous_flight/autonomy_real/real_experiment_launch/launch/full_autonomy.launch` (refer to
`~/catkin_ws/src/kr_autonomous_flight/autonomy_sim/gazebo_sim/gazebo_utils/launch/full_sim.launch` for explanation on related parameters)




# **Communication and ROS master setup**:

Set up the robot as the ROS master, this is **very important** if your robot is going to lost communication with the ground station at some point. 

Set up the communication without a PicoStation: the robot's wifi card needs to be configured as an access point (sending out a hotspot), and connect your ground station to that network. If you do it the other way around, once the communication is lost, the ROS master will be killed.

Set up the communication using a PicoStation: [this document](https://github.com/KumarRobotics/kr_autonomous_flight/wiki/New-Robot:-PicoStation) should be helpful.

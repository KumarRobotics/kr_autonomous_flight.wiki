# **Setup the ground station**: 
On the ground station (a PC you use to send commands, waypoints, etc., to robot), set up the "client" module, you can either:

[Build from source](https://github.com/KumarRobotics/kr_autonomous_flight/wiki/Building-from-Source)

[Using docker](https://github.com/KumarRobotics/kr_autonomous_flight/wiki/Build-Using-Docker)


# **Setup the robot:**
## **Building and installing the autonomy stack**:

[Build from source](https://github.com/KumarRobotics/kr_autonomous_flight/wiki/Building-from-Source)

[Using docker](https://github.com/KumarRobotics/kr_autonomous_flight/wiki/Build-Using-Docker)



## **Building additional packages**
```
cd catkin_ws/src/kr_autonomous_flight
vcs import < external_real_robot.yaml
vcs pull
cd ../..
```
3. Build your code again
```
catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release
catkin build
```




## **Important parameter files you should modify according to your purpose**:
`catkin_ws/src/kr_autonomous_flight/autonomy_core/control/control_launch/config/trackers_mp.yaml`

`catkin_ws/src/kr_autonomous_flight/autonomy_core/map_plan/map_plan_launch/config/mapper.yaml`




## **A video tutorial**: TODO


# **Communication and ROS Master Setup**:


For setting up the communication, [this document](https://github.com/KumarRobotics/kr_autonomous_flight/wiki/New-Robot:-PicoStation) should be helpful.

Setting up the robot as the ROS master (which is **very important** if your robot is going to lost communication with the ground station at some point) [this document](https://github.com/KumarRobotics/kr_autonomous_flight/wiki/New-Robot:-PicoStation) should be helpful.




# **Launch the experiment**:
ssh into your robot's onboard computer, start a ROS master there.

On the robot side, execute the following command:
```
roslaunch real_experiment_launch full_autonomy.launch
```

On the ground station side, execute the following command:
```
roslaunch client_launch client.launch
```

Then, click the commands and send waypoints using the client rqt GUI, similar to the example shown in [Gazebo instructions](https://github.com/KumarRobotics/kr_autonomous_flight/wiki/Gazebo-Simulation-Setup#using-our-example-environment).

Click `motors on` after the robot gets commands (i.e., when the commands in rqt GUI window become non-zero). Wait for several seconds, click `take off` in rqt GUI, and you should see the UAV take off.

(Troubleshooting)If the robot does not behave as expected (take off, go to waypoints, etc.), it might be because of the packet loss in communication, and you should try clicking again on the rqt GUI.


(Troubleshooting) If the robot does not take off. You don't have to relaunch. Instead, you can try clicking the rqt GUI again in the following order:
`motors off -> motors on -> take off`
If the robot still does not take off, kill the ROS master and relaunch.

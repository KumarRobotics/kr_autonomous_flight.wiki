### Building the repo for real-world experimetns
1. Follow the instructions outlined in [Building from Source](https://github.com/KumarRobotics/kr_autonomous_flight/wiki/Building-from-Source).
2. Get the third party dependencies packages required for real world experiments:
```
cd catkin_ws/src/kr_autonomous_flight
vcs import < external_real_robot.yaml
vcs pull
cd ../..
```
3. Build your code again
```
catkin build
```



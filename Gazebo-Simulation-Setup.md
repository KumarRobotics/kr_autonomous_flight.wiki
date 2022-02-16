# Gazebo Simulation Setup
1. Make sure you have Gazebo and ROS (ubuntu 18 + ROS melodic OR ubuntu 20 + ROS noetic) intalled.
2. **Build the autonomy stack**:

    Build from source: https://github.com/KumarRobotics/kr_autonomous_flight/wiki/New-Robot:-From-Source

    Using docker: https://github.com/KumarRobotics/kr_autonomous_flight/wiki/New-Robot:-Using-Docker

3. **Using our example environment**:

        ```
        source /path_to_your_workspace/devel/setup.bash
        roslaunch gazebo_utils full_sim.launch
        ```

4. **Using your own environment**:

        ```
        source /path_to_your_workspace/devel/setup.bash
        roslaunch gazebo_utils full_sim.launch
        ```
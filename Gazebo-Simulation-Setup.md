# Gazebo Simulation Setup

## **Building and installing the autonomy stack**:

    Build from source: https://github.com/KumarRobotics/kr_autonomous_flight/wiki/New-Robot:-From-Source

    Using docker: https://github.com/KumarRobotics/kr_autonomous_flight/wiki/New-Robot:-Using-Docker

## **Important parameter files you should modify according to your purpose**:
YOUR_WORKSPACE_DIRECTORY/src/kr_autonomous_flight/autonomy_core/control/control_launch/config/trackers_mp.yaml
YOUR_WORKSPACE_DIRECTORY/src/kr_autonomous_flight/autonomy_core/map_plan/map_plan_launch/config/mapper.yaml

## **Using our example environment**:

        ```
        source YOUR_WORKSPACE_DIRECTORY/devel/setup.bash
        roslaunch gazebo_utils full_sim.launch
        ```

## **Using your own environment**:

YOUR_WORKSPACE_DIRECTORY/src/mrsl_quadrotor/mrsl_quadrotor_launch/launch/spawn.launch 

Change the value of "world_name" in the following line
```
<arg name="world_name" value="$(find mrsl_quadrotor_description)/worlds/$(arg world).world"/>
```
to point to the Gazebo world file of your own, i.e.,
```
<arg name="world_name" value="PATH_TO_YOUR_WORLD_FILE/YOUR_FILE_NAME.world"/>
```

You can also make further changes, e.g. use different robots, refer to the following files for details:
```
YOUR_WORKSPACE_DIRECTORY/src/kr_autonomous_flight/autonomy_sim/gazebo_sim/gazebo_utils/launch/simulation.launch 
YOUR_WORKSPACE_DIRECTORY/src/mrsl_quadrotor/mrsl_quadrotor_launch/launch/spawn.launch 
YOUR_WORKSPACE_DIRECTORY/src/mrsl_quadrotor/mrsl_quadrotor_launch/launch/gazebo.launch 
```

**be careful:** only the default robot falcon4_os1_XXX have well-tuned gains, once you change the robot, you need to re-tune controller gains, by changing the following file
```
YOUR_WORKSPACE_DIRECTORY/src/kr_autonomous_flight/autonomy_sim/gazebo_sim/gazebo_utils/config/falcon4_os1_so3_gains.yaml
``` 

The explanation of the parameters in the controller gains YAML file can be found here: https://github.com/KumarRobotics/kr_autonomous_flight/wiki/so3_control_config

# High-level design
Any SLAM module can be integrated into our autonomy stack. The idea is that, if the SLAM correct drift in odometry, we will not directly use the SLAM-estimated pose for planning and control. Instead, we use the so-called two-reference-frame system setup to compensate for odometry drift (This allows reusing the motion primitive graph, speeding up the replan process while guaranteeing planner optimality and controller stability).

The SLAM module needs to publish /robot_ns/odom to /robot_ns/map transform, which will be used by the local-global-replanner in this autonomy stack to guide the robot to plan drift-compensated trajectories, as shown in `kr_autonomous_flight/autonomy_core/state_machine/state_machine_core/src/local_global_replan_server.cpp` this file (TransformGlobalGoal function).

Our semantic SLAM for forest under-canopy environment is open-sourced here: https://github.com/KumarRobotics/sloam.

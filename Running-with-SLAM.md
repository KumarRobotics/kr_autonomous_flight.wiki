# High-level design
Any SLAM module that has 6 DOF pose estimation capabilities can be used to correct odometry drift while running our autonomy stack. 

The idea is that, since the odometry system outputs high-frequency smooth estimates and the SLAM system outputs more accurate but less smooth estimates (e.g. jumps in pose estimates upon loop closure), we do not directly use the SLAM-estimated pose for planning and control. Instead, we use the two-reference-frame system setup to compensate for the odometry drift (this allows reusing the motion primitive graph, speeding up the replan process while guaranteeing planner optimality and controller stability). For more details please refer to our [paper](https://arxiv.org/abs/2109.06479) section IV-D-(3) `Real-time drift compensation module`.

The SLAM module needs to publish the transformation between the odometry reference frame (/ROBOT_NAMESPACE/odom) and the SLAM reference frame (/ROBOT_NAMESPACE/map), which will be used by the local-global-replanner in this autonomy stack to guide the robot to plan trajectories to drift-compensated goals, as shown in `kr_autonomous_flight/autonomy_core/state_machine/state_machine_core/src/local_global_replan_server.cpp` this file (TransformGlobalGoal function).

Our semantic SLAM for forest under-canopy environment is open-sourced here: https://github.com/KumarRobotics/sloam.

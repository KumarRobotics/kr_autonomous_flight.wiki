
Our position controller requires two parameters to be configured: 
 - Thrust/rpm and rpm/throttle parameters
 - PID Gains

### Quadcopter Parameters
TODO: Alex how to find these?
```
<arg name="thrust_vs_rpm_coeff_a" default="4.424e-7"/>
<arg name="thrust_vs_rpm_coeff_b" default="-2.846e-4"/>
<arg name="thrust_vs_rpm_coeff_c" default="1.780e-1"/>

<arg name="rpm_vs_throttle_coeff_a" default="5548"/>
<arg name="rpm_vs_throttle_coeff_b" default="457.2"/>
```
### PID Control Gains
```
gains:
  pos: {x: 7.4, y: 7.4, z: 10.4} # position gains
  vel: {x: 4.8, y: 4.8, z: 6.0} # velocity gains
  ki:  {x: 0.00, y: 0.00, z: 0.00} # position error integral gains
  kib: {x: 0.00, y: 0.00, z: 0.00} # body-frame position error integral gains, NOT used in actual control calculation, not important
  rot: {x: 1.5, y: 1.5, z: 1.0} # rotation gains, only used in so3_trpy_control, NOT used in so3_control, not important
  ang: {x: 0.13, y: 0.13, z: 0.1} # angular velocity gains, only used in so3_trpy_control, NOT used in so3_control, not important

corrections: # corrections are only used in so3_trpy_control, NOT used in so3_control, not important
  kf: 0.0e-08
  r: 0.0
  p: 0.0

max_pos_int:   0.5 #  position error integral term limit, if ki=0, this term is not important
max_pos_int_b: 0.5 # body-frame position error integral term limit, NOT used in actual control calculation, not important
```
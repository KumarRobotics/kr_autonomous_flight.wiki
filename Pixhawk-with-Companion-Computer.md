### Communicating the Flight Controller with the Companion Computer

The communication between the companion computer and Pixhawk is done through the `TELEM 2` port and an `UART -> USB adapter`. The PX4 website has good documentation on [how to set this up.](https://docs.px4.io/master/en/companion_computer/pixhawk_companion.html)

We also have complimentary material on this process [here](https://kumar-robotics-github-documentation.readthedocs.io/en/master/references/hardware/computation/pixhawk.html).


Note that this step is very important:
```
usermod -a -G tty ros-user
usermod -a -G dialout ros-user
```
and reboot
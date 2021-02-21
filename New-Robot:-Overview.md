## Hardware Setup

Setup 
## Computer Setup
 
Create a new env file (emu*.sh) in env_files directory that specifies environmental variables for the new robot to be passed into the docker containers. 

## [Setup Picostation](https://github.com/chenste/autonomy_stack/wiki/New-Robot:-PicoStation)
## [Setup Ouster](https://github.com/chenste/autonomy_stack/wiki/New-Robot:-Ouster-OS-1)

 
* Specify the ROS_MASTER_URI as the IP address of the drone Picostation network IP



2. Setup Ouster: 
* Specify the OS1_HOSTNAME as the IP address of the Ouster
* Specify the OS1_UDP_DEST as the IP address of the drone Ouster network IP
* Specify the OS1_LIDAR_MODE as 2048x10 (or desired mode, default 1024x10). Note this will additionally need to be configured on the Ouster device. 
3. Setup Stereo-IMU:

Create a 


# Quick Start

This guide is more a resume on ROS command
We assume you have a working bot.

## Run the virtual machine

[VM](https://github.com/lawrence-iviani/Plutobot/wiki/Installation#virtual-box-image)

![](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/running_VM.PNG)

### RvizFiles

[Linobot original file rviz](https://github.com/lawrence-iviani/Plutobot/tree/master/rviz)

[Modified file rviz](https://github.com/lawrence-iviani/Plutobot_docs/pluto_rviz)

## Launch file

Connect via SSH to the bot and run the following files or service

### minimal: 

`roslaunch plutobot minimal`
OR
`rosservice call /check_pluto_node minimal`


### bringup:

`roslaunch plutobot bringup`
OR
`rosservice call /check_pluto_node bringup`

### slam:

`roslaunch plutobot slam`
OR
`rosservice call /check_pluto_node slam`

### navigation:

`roslaunch plutobot navigation`
OR
`rosservice call /check_pluto_node navigation`

**NOTE: slam and navigation cannot run together!**
**NOTE: navigation via webapp can be launched but not specific command for navigation are implemented**

## Start and acquiring a map
Via webapp start the nodes bringup and slam

Navigate the robot with the web interface
![](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/WebApp_MiniInstructions.PNG)

## Saving a map
See [Saving the map](https://github.com/linorobot/linorobot/wiki/6.-Creating-a-Map#63-saving-the-map)
on original linobot

## Start a navigation
See on original linobot [Starting Navigation](https://github.com/linorobot/linorobot/wiki/7.-Autonomous-Navigation)



# Test/Troubleshooting

## Wifi

* I can't connect to the robot

Check the wifi and connect via windows

![](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/TS_wifi.PNG)

Execute an ssh to the device or connect with the web browser to (e.g http://10.42.0.1 )

* If you are not able to resolv a name and your network is configure check the [ name server](https://en.wikipedia.org/wiki/Resolv.conf)

## Node as service
If some service is unavailable (e.g. check via command top on embedded PC)
Check [Start a ros service](https://github.com/lawrence-iviani/Plutobot/wiki/Starting-ROS-services#usage)

## lino_base configuration

[Power train parameter, teensy FW](https://github.com/linorobot/linorobot/wiki/2.-Base-Controller#21-uploading-the-firmware)

Configuration size etc

## Motor Verification and ESC calibration

[Configure and calibrate ESC](https://github.com/lawrence-iviani/Plutobot/wiki/BASE-CONTROL,-Configure-ESC-,-IMU-and-Tuning-PID-controller-for-the-base#calibrate-esc)

## RPM Check

https://github.com/linorobot/linorobot/wiki/2.-Base-Controller#23-running-the-robot

Example of unreliable RPM

![RPM_error_rpm](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/RPM_error_rpm.PNG)

![RPM_error_rpm](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/RPM_%20no_median_void.PNG)

a good reading (with the implemented Median filter of length 3 samples)

![RPM_median_ 3_ bwd](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/RPM_median_3_bwd.PNG)

## RPM and PWM

There is a normal resistance to move, this is used to set the parameter 

![RPM_median_ 3_ bwd](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/pwm_vs_rpm.PNG)

`#define PWM_POSITIVE_MIN_THRESHOLD 16	 	  // The minimum threshold for pwm in brushless control, it maps the 0 to PWM_POSITIVE_MIN_THRESHOLD. An offset for the 0 to PWM MAX`

  `#define PWM_NEGATIVE_MIN_THRESHOLD -55//  	  // The minimum threshold for pwm in brushless control. it maps the 0 to PWM_NEGATIVE_MIN_THRESHOLD. An offset for the 0 to PWM MIN`

in [teensy/firmware/lib/config/lino_base_config.h](https://github.com/lawrence-iviani/Plutobot/blob/master/teensy/firmware/lib/config/lino_base_config.h)

Forward
![RPM_median_3_ bwd](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/FWD_Left%200.2ms.PNG)

Rotatin
![RPM_median_ 3_ bwd](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/ROT_CW_-40.PNG)

## Sensor Static TF

[ROS Coordinate frames](https://www.ros.org/reps/rep-0105.html)

## IMU Calibration 

[IMU message definition](https://answers.ros.org/question/200480/imu-message-definition/)

[Calibrate IMU](https://github.com/lawrence-iviani/Plutobot/wiki/BASE-CONTROL,-Configure-ESC-,-IMU-and-Tuning-PID-controller-for-the-base#imu)

Normal IMU direction (is pointed to the top)
![RPM_median_ 3_ bwd](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/IMU_normal_position.PNG)

IMU left side
Bot on onde side IMU direction 
![RPM_median_ 3_ bwd](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/IMU_left_side.PNG)




## PID Configuration and Min/Max threshold PWM

[PID Linobot](https://github.com/linorobot/linorobot/wiki/2.-Base-Controller#24-calibrating-pid)

New PWM detection

TODO: image about minimum threshold PWM

## Odometry

[Original Odometry Page Linobot](https://github.com/linorobot/linorobot/wiki/3.-Odometry)

Odometry message, sensor fusion (there is an error in the original page)
![](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/ODOM_Sensor_fusion.PNG)


Example of wrong positioning

![](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/ODOM_wrong_1.PNG)


Quick check, rotate 360 degrees and move for example one meter (check the grid distance in 
![](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/CHECK_LINEAR_DISTANCE_end.png)

![](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/CHECK_LINEAR_DISTANCE_start.png)

Be sure your grid is set to the proper value

![](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/grid_1mt.PNG)


It should be possible to make a complete loop
![](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/CHECK_ODOM_PATH.png)


## Laser

[See Lidar page Configuration](https://github.com/lawrence-iviani/Plutobot/wiki/Configure-the-LIDAR-and-the-Pi---Lidar-net-(Lidar-with-Networking))

**Check the encoder readings**

Next, check if the encoder readings are correct from the terminal where you ran minimal.launch. All encoder readings must increase as you drive forward, and decrease as you drive in reverse.

![base direction](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/RPM_encoder.png)

to activate, enable the debug level, on the target bot 

`rosservice call /rosserial_lino/set_logger_level "{logger: rosout, level: debug}"`

NOTE, this won't work if the flag DEBUG is not enabled see [firmware.ino](https://github.com/lawrence-iviani/Plutobot/blob/master/teensy/firmware/src/firmware.ino)

## SLAM Test

Normal SLAM

After acquiring a map see howto
![](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/slam_1.png)

![](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/map_example_1.png)

With very wrong positioning

![](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/map_wrong1.PNG)
![](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/map_wrong3.PNG)
![](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/map_wrong2.PNG) 

Acceptable

![](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/house1.PNG) 


## Navigation Test



# Quick Start

This guide is more a resume on ROS command
We assume you have a working bot.

## Launch file

Connect via SSH and run the follow files or service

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

## WebApp

## 

# Test/Troubleshooting

## Wifi

* I can't connect to the robot

Check the wifi and connect via windows

![](https://github.com/lawrence-iviani/Plutobot_docs/blob/master/imgs/wiki/TS_wifi.PNG)

Execute an ssh to the device or connect with the web browser to (e.g http://10.42.0.1 )

* If you are not able to resolv a name and your network is configure check the [ name server](https://en.wikipedia.org/wiki/Resolv.conf)



## lino_base configuration

[Power train parameter, teensy FW](https://github.com/linorobot/linorobot/wiki/2.-Base-Controller#21-uploading-the-firmware)

Configuration size etc

## Motor Verification and ESC calibration

[Configure and calibrate ESC](https://github.com/lawrence-iviani/Plutobot/wiki/BASE-CONTROL,-Configure-ESC-,-IMU-and-Tuning-PID-controller-for-the-base#calibrate-esc)

## RPM Check

https://github.com/linorobot/linorobot/wiki/2.-Base-Controller#23-running-the-robot

Spike and video about transmission

**TODO: image about PWM SPIKES**

## Sensor Static TF

[ROS Coordinate frames](https://www.ros.org/reps/rep-0105.html)

## IMU Calibration 

[IMU message definition](https://answers.ros.org/question/200480/imu-message-definition/)

[Calibrate IMU](https://github.com/lawrence-iviani/Plutobot/wiki/BASE-CONTROL,-Configure-ESC-,-IMU-and-Tuning-PID-controller-for-the-base#imu)


## PID Configuration and Min/Max threshold PWM

[PID Linobot](https://github.com/linorobot/linorobot/wiki/2.-Base-Controller#24-calibrating-pid)

New PWM detection

TODO: image about minimum threshold PWM

## Odometry

[Original Odometry Page Linobot](https://github.com/linorobot/linorobot/wiki/3.-Odometry)

Quick check, rotate 360 degrees and move one meter



## Laser

[See Lidar page Configuration](https://github.com/lawrence-iviani/Plutobot/wiki/Configure-the-LIDAR-and-the-Pi---Lidar-net-(Lidar-with-Networking))

## SLAM Test

## Navigation Test



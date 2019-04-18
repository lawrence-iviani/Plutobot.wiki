# Install embedded system
## Linux Distribution
This remarkable company of robots [Ubiquity Robotics](https://ubiquityrobotics.com/) distributes an interesting pair of images for development (Virtualbox & Raspberry)


## Embedded image
https://downloads.ubiquityrobotics.com/pi.html 
https://cdn.ubiquityrobotics.net/2018-11-15-ubiquity-xenial-lxde-raspberry-pi.img.xz 
Later versions probably could be used

## Virtual Box Image
At today, latest is  workstation-1.0.1 	
https://downloads.ubiquityrobotics.com/vm.html

# Wifi and Login
user : ubuntu
Pwd : ubuntu

# Install development system
1.3 Linorobot Installation

SSH to your **embedded robot computer** and clone the install package:

cd
git clone https://github.com/lawrence-iviani/Plutobot
cd lino_install

For Raspberry Pis it is recommended to have a swap file to prevent the initial build from failing. You can disable this once the installation is done.

sudo apt-get install dphys-swapfile


On your development computer, install the packages you need for configuration and visualization:

cd ~/catkin_ws/src
git clone https://github.com/linorobot/lino_pid.git
git clone https://github.com/linorobot/lino_msgs.git
git clone https://github.com/linorobot/lino_visualize.git
sudo apt-get install ros-$(rosversion -d)-teleop-twist-keyboard
cd .. && catkin_make


-----------------------------------------------------------
Run the install file where:

base = 2wd, 4wd, ackermann, mecanum

sensor = xv11, rplidar, ydlidar, hokuyo, kinect, realsense

./install base sensor

example:

./install 2wd xv11

Do take note that for IP based Hokuyo lidars, you will be prompted to key in the IP address (Default: 192.168.0.10). For USB based Hokuyo lidars, press 'Enter' to skip.

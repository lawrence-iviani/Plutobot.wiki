# robot_upstart

To run Pluto in a headless (no monitor, no keyboard) production embedded system  a couple of services has to be launched at startup.

To manage this tedious job install and use http://wiki.ros.org/robot_upstart

http://docs.ros.org/jade/api/robot_upstart/html/

# Usage

The basic or one-off usage is with the install script, which can be as simple as:

`$ rosrun robot_upstart install  rosbridge_server/launch/rosbridge_websocket.launch`

This will create a job called rosbridge_websocket on your machine, which launches rosbridge_websocket.launch. It will start automatically when you next start your machine, or you can bring it up and down manually:

`$ sudo service rosbridge_websocket start`

`$ sudo service rosbridge_websocket stop`

For pluto service, it is mostly the same but a hotfix to apply:

**Add the LINOLIDAR variable to the automatic generated file in /usr/sbin/pluto-start**

Find at the end of the file this part:

`export ROS_HOSTNAME=$(hostname)`

`export ROS_MASTER_URI=http://127.0.0.1:11311`

`export ROS_HOME=${ROS_HOME:=$(echo ~ubuntu)/.ros}`

`export ROS_LOG_DIR=$log_path`


and modify accordingly to .bashrc in the ubuntu home folder:
* See [Lidar ROS env](https://github.com/lawrence-iviani/Plutobot/wiki/Configure-the-LIDAR-and-the-Pi---Lidar-net-(Lidar-with-Networking)#ros-environment)
* and see for [Wifi IP](https://github.com/lawrence-iviani/Plutobot/wiki/Wifi-Network#configure-ros-over-network-dev-pc----control----embedded-pi)
* [Lino base ROS env](https://github.com/lawrence-iviani/Plutobot/wiki/Linobase-Firmware#ros-environment)

In this case, the lines become:

`export ROS_HOSTNAME=10.42.0.1`

`export ROS_MASTER_URI=http://10.42.0.1:11311`

`export ROS_HOME=${ROS_HOME:=$(echo ~ubuntu)/.ros}`

`export ROS_LOG_DIR=$log_path`

`export LINOLIDAR=sick_tim_5xx`

`export LINOBASE=2wd`


**Note that if you regenerated the service the above modification will be overwritten**


At this point to run the service for pluto, just 

`$ sudo service pluto start`

`$ sudo service pluto stop`

At this point I saw that rosbridge socket dies if run before the roscore run by the ubiquity robot.
This means it has to wait. I found the better way is to run everything as rc.local in the system V service management.

Edit as root the file /etc/rc.local, whatever is inside add at the end (JUST  BEFORE exit 0):

`/usr/sbin/rosbridge-start`

Reboot and check with 

` ps ax` 

`python /opt/ros/kinetic/lib/rosbridge_server/rosbridge_websocket __name:=rosbridge_websocket __log:=/tmp/735827f0-d0dc-11e5-b39d-b827eb8dbecd/rosbridge_websocket-2.log`



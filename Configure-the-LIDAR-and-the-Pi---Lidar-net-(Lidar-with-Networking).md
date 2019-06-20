
This part is inherited from https://github.com/linorobot/linorobot/wiki/4.-Laser-Sensor
and used to integrate  the [SICK TIM571](https://www.sick.com/de/en/detection-and-ranging-solutions/2d-lidar-sensors/tim5xx/tim571-2050101/p/p412444)
![Sick Sensor](https://cdn.sick.com/media/150/5/25/025/IM0051025.png)

# Set the local network

## Pi
In order to work together the Lidar and the Pi communicate via ethernet (also USB would be possible) with a LAN.
To start is good to put a switch in between to have connected your PC, the LIDAR and the Pi.

_The configuration refer to be connected to a simple local network. _
_The one I have created is 192.168.0.0/24 with fix IP for Lidar(192.168.0.50) and Pi(192.168.0.51). _
_Change accordingly to your need, this was for an easy debug configuartion._

In order to setup a static IP, I didn't find a better working way to set the static IP address (the ubiquity image seems to use something very specific ? Or just becoming old?)

check your network name (normally is eth0 but here the MAC address is used instead) by running ifconfig in a console on the embedded PC

![mac address eth0 pluto PI](https://drive.google.com/open?id=1MnrXcbqzaIh73Q56bZlDQIGj3paAcUR9/view)

You should find something starting for enxb827 ....... the last part is the mac address HW specific.

Use as superuser vi, nano or transfer with an editor (BUT BE CAREFUL ABOUT THE ENDLINE, Windows uses another endline than Unix so the script could not work)

> sudo vi /etc/rc.local 

and add this line

> ifconfig -v enxb827eb8dbecd 192.168.0.51 netmask 255.255.255.0 up 

or  for debugging purpose

`ifconfig -v enxb827eb8dbecd 192.168.0.51 netmask 255.255.255.0 up 1>/home/ubuntu/pluto_service_lastboot_err 2>/home/ubuntu/pluto_service_lastboot_stdout`


Check the file attribute, should be exectuable by all
> -rwxr-xr-x 1 root root 577 Jun 20  2019 /etc/rc.local*

Reboot and check the IP is correct.

## Lidar

In order to configure the lidar, on a windows machine download from the SICK website the latest version of [SOPAS](https://www.sick.com/de/en/search?text=sopas)

We have used the version 2018.3

Intuitively go through the software and detect your Lidar 

The Lidar start on net 192.168.0.1, this could conflict ending with the device being not reachable with your configuration.

_Probably you have to adjust your network for the first configuration_

Detection and connection, you should see something like this

![device connection](https://drive.google.com/open?id=1vf9nvT85nagxZpVSv-UjRJ8zJCp_dC0R/view)

Change the IP to be compatible your LAN

![lidar_net_config](https://drive.google.com/open?id=1XiXySWEb4MpkSKAhYVAjDwLrig2MxQV_/view)

If everything is working at network connection you should be able to ping the Lidar from the PI and if your PC is in the same LAN you can also connect to the sensor

![detection example](https://drive.google.com/open?id=1ifCq4ys8CGX9Q4rb-Ik6e6UReHXeg3e5/view)


# ROS Environment
To achieve full autonomy, navigation stack requires a robot to have at least one source of laser information to perceive the robot's environment and avoid obstacles along its way. Linorobot supports multiple LIDAR and 3D depth sensors configurable through an env variable LINOLIDAR. This configuration is done MANUALLY during installation. You can run:

echo $LINOLIDAR

on your robot's computer to check the configured LIDAR for your build. It should be SICK

If not check the .bashrc

If you're using a different LIDAR sensor, change the default launch file in laser.launch to run the correct ROS driver during run time. Here are some good tips from Clearpath Robotics how to select the right sensor for your application.


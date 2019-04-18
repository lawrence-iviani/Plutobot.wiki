We assume you are running an ubiquity distribution, change the IP addresses accordingly

Cable Connection
This depends on the configuration of your LAN. A tool to investigate can be ipscan


Configure your ROS network so your development computer knows where the ROS Master(robot's computer) is within your local network. First, find out the ip-address of your robot's computer and development computer:

ifconfig

Robot's computer:

export ROS_MASTER_URI=http://<robot-ip>:11311
export ROS_HOSTNAME=<robot-ip>

Development computer:

export ROS_MASTER_URI=http://<robot-up>:11311
export ROS_HOSTNAME=<devcom-ip>

You can automate this process so you don't have to re-do it every time you open a new terminal.

Robot's computer:

echo "export ROS_MASTER_URI=http://<robot-ip>:11311" >> ~/.bashrc
echo "export ROS_HOSTNAME=<robot-ip>" >> ~/.bashrc

Development computer:

echo "export ROS_MASTER_URI=http://<robot-ip>:11311" >> ~/.bashrc
echo "export ROS_HOSTNAME=<devcom-ip>" >> ~/.bashrc

Take note that once the ip-address of the machine has changed, you need to reconfigure your ROS_MASTER_URI and ROS_HOSTNAME again.
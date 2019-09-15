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

or for pluto

`$ sudo service pluto start`

`$ sudo service pluto stop`

At this point I saw that rosbridge socket dies if run before the roscore run by the ubiquity robot.
This means it has to wait. I found the better way is to run everything as rc.local in the system V service management.

Edit as root the file /etc/rc.local, whatever is inside add at the end (JUST  BEFORE exit 0):

`/usr/sbin/rosbridge-start`

Reboot and check with 

` ps ax` 

`python /opt/ros/kinetic/lib/rosbridge_server/rosbridge_websocket __name:=rosbridge_websocket __log:=/tmp/735827f0-d0dc-11e5-b39d-b827eb8dbecd/rosbridge_websocket-2.log`



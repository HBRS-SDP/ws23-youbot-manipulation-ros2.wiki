Welcome to the ws23-youbot-manipulation-ros2 wiki!
# Workspace setup:
* Using Ubuntu: 22.04 (Jammy) and ROS2 Rolling as base. In this step you are going to setup a new workspace and install required dependencies to be able to simulate the youBot and move it using joint state publisher GUI.
## 1. Execute below commands to install dependencies
```
apt update
apt install gedit python3-pip ros-rolling-twist-mux ros-rolling-moveit ros-rolling-urg-node 
apt install ros-rolling-ros2-control ros-rolling-joint-state-publisher-gui
```
## 2. Install specified version of pip
```
pip install setuptools==58.2.0
```
## 3. Create a new workspace
```
mkdir -p /home/mir/src && cd /home/mir/src
```
## 4. Clone ROS packages
```
git clone -b rolling https://github.com/b-it-bots/mas_industrial_robotics
git clone -b ros2 https://github.com/mas-group/brics_actuator.git
git clone -b foxy-devel https://github.com/mas-group/youbot_description.git
git clone -b foxy-devel https://github.com/mas-group/youbot_driver.git
git clone -b foxy-devel https://github.com/mas-group/youbot_driver_ros_interface.git
```
## 5. Source your ROS distibution
```
. /opt/ros/rolling/setup.sh
cd /home/mir
```
## 6. Build your colcon environment
```
colcon build --executor sequential --parallel-workers 4
export ROBOT=youbot-brsu-2
source install/local_setup.bash
```
## 7. Launch youBot bringup:
```
ros2 launch mir_bringup view_youbot.launch.py
```
## 8. In another terminal, run below commands
```
source /opt/ros/rolling/setup.sh
source /home/mir/install/local_setup.bash
rviz2
```
## 9. Load rviz_conf into rviz

* Workspace setup is completed, you should be able to see the youBot model now and control it with joint state publisher GUI

[![Screenshot-2023-10-28-112119.png](https://i.postimg.cc/bNQbDSXp/Screenshot-2023-10-28-112119.png)](https://postimg.cc/dLVDg1tx)
***

# Installation of the customized package:
* In this step, you are installing the customized package for youBot manipulation and config your system in a way that makes you able to control the real robot's arm.
## 1. Clone the customized package from GitHub
```
git clone https://github.com/HBRS-SDP/ws23-youbot-manipulation-ros2.git
```
* Build source files:
```
colcon build --packages-select mir_youbot_manipulation
```
* Source your local setup:
```
source install/local_setup.bash
```
* For every new build, run below command:
```
sudo setcap cap_net_raw+ep install/mir_youbot_manipulation/lib/mir_youbot_manipulation/youbot_manipulation
```
## 2. Connect the ethernet cable to the youBot
* There are two options:
    1. Connect the ethernet cable directly to the base
    2. Connect the ethernet cable to youBot's arm
* Get your ethernet interface name
```
ip a
```
* Navigate to below directory:
```
cd ./home/mir/install/youbot_driver/share/youbot_driver/config/
```
* Interface name from `ip a` should match the content of `youbot-ethercat.cfg` file, otherwise, edit the config file and change the name.
* Edit manipulator config file to set the joint ids
```
gedit youbot-manipulator.cfg
```
* Modify `youbot_manipulator.cfg` according to:
  1. If ethernet cable is connected directly to the base controller, joint ids should start from 5 to 9
  2. If ethernet cable is connected to the arm, joint ids should start from 1 to 5
## 3. Edit ROS config file
```
gedit /etc/ld.so.conf.d/ros.conf
```
* Create a new file with this name if doesn't exist.
* Add below lines to the file
```
/opt/ros/rolling/lib
/opt/ros/rolling/lib/x86_64-linux-gnu
```
* Execute this command:
```
sudo ldconfig
```
## 4. Run your package
```
ros2 run mir_youbot_manipulation youbot-manipulation
```

* At this step, you should be able to see the youBot's arm movement.
## TurtleBot3 command-line
### Xacro
- [turtlebot3_burger.urdf.xacro](https://github.com/RobotCitizens/ros-course-material/blob/main/code/lecture6/turtlebot3_burger.urdf.xacro)
- [turtlebot3_burger.gazebo.xacro](https://github.com/RobotCitizens/ros-course-material/blob/main/code/lecture6/turtlebot3_burger.gazebo.xacro)

### TurtleBot3 simulation
- `cd ~/tutorial_ws/src/`
- `git clone -b noetic-devel https://github.com/ROBOTIS-GIT/turtlebot3_simulations.git`
- `sudo apt install -y ros-noetic-turtlebot3-msgs ros-noetic-turtlebot3-description ros-noetic-xacro ros-noetic-gazebo-plugins`
- `echo "export TURTLEBOT3_MODEL=burger" >> ~/.bashrc`
- `cd ../`
- `catkin_make`
- `rospack profile`

### TurtleBot3 world
- `roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch`
- `roslaunch turtlebot3_gazebo turtlebot3_world.launch`
- `roslaunch turtlebot3_gazebo turtlebot3_house.launch`

### Run TurtleBot3 world
- `roscore`
- `roslaunch turtlebot3_gazebo turtlebot3_world.launch`
- `rostopic list`
- `rostopic info /cmd_vel`
- `rqt`

### RVIZ
- `sudo apt install ros-noetic-rviz`
- `rviz`

### Run TurtleBot3_gazebo with RVIZ
- `roscore`
- `roslaunch turtlebot3_gazebo turtlebot3_world.launch`
- `rviz`
- `rqt`

## Raspberry Pi command-line
### Raspberry Pi OS
- [link](https://www.raspberrypi.com/software/)

### ROS installation
- `sudo rm -f /usr/bin/python`
- `sudo ln -s /usr/bin/python3 /usr/bin/python`
- `sudo apt update` **_Optional_
- `sudo apt install curl` **_Optional_
- `sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`
- `curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -`
- `sudo apt update`
- `sudo apt install python3-rosdep python3-rosinstall-generator python3-vcstool build-essential`
- `sudo rosdep init`
- `rosdep update`
- `mkdir ~/ros_catkin_ws`
- `cd ~/ros_catkin_ws`
- `rosinstall_generator desktop --rosdistro noetic --deps --tar > noetic-desktop.rosinstall`
- `mkdir ./src`
- `vcs import --input noetic-desktop.rosinstall ./src`
- `rosdep install --from-paths ./src --ignore-packages-from-source --rosdistro noetic -y`
- `./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release`
- `echo "source ~/ros_catkin_ws/install_isolated/setup.bash" >> ~/.bashrc`
- `source ~/.bashrc`
- `roscore`

### SSH installation
- `sudo apt install openssh-server`
- `ssh pi@localhost`
- `ifconfig`

### MultipleNode
#### Master (Computer)
- `sudo apt install net-tools`
- `ifconfig`
- `export ROS_MASTER_URI=http://<master_ip>:11311`
- `export ROS_IP=<master_ip>`
- `roscore`

#### Slave (Raspberry Pi)
- `export ROS_MASTER_URI=http://<master_ip>:11311`
- `export ROS_IP=<slave_ip>`
- `rostopic list`
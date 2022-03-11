## Navigation & Mapping command-line

### Mapping
- `sudo apt install ros-noetic-turtlebot3-slam ros-noetic-gmapping ros-noetic-map-server`

### Use SLAM with TurtleBot3 in Gazebo
- Open Terminal
     - `roscore`
- Open another Terminal
     - `roslaunch turtlebot3_gazebo turtlebot3_world.launch`
- Open another Terminal
     - `roslaunch turtlebot3_slam turtlebot3_slam.launch slam_methods:=gmapping`
- Open another Terminal
     - `roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch`

- Open new Terminal (For save map)
     - `rosrun map_server map_saver -f ~/map`

### TF2
- Installation
     - `sudo apt install ros-noetic-tf2`

### Turtlebot_tf
-  Installation
     - `sudo apt install ros-noetic-turtle-tf2 	ros-noetic-tf2-tools ros-noetic-tf`
- Run
     - Open Terminal
          - `roscore`

     - Open another Terminal
          - `roslaunch turtle_tf2 turtle_tf2_demo.launch`

     - Open another Terminal
          - `rviz`

### Use navigation with TurtleBot3 in Gazebo
- Installation
     - `sudo apt install ros-noetic-turtlebot3-navigation ros-noetic-dwa-local-planner`
- Run
     - Open Terminal
          - `roscore`

     - Open another Terminal
          - `roslaunch turtlebot3_gazebo turtlebot3_world.launch`

     - Open another Terminal
          - `roslaunch turtlebot3_navigation turtlebot3_navigation.launch map_file:=$HOME/map.yaml`

     - Open another Terminal
          - `roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch`

### Tuning Guide
- [navguide.pdf](https://github.com/RobotCitizens/ros-course-material/blob/main/document/navguide.pdf)

### move_base
- [move_base](http://wiki.ros.org/move_base)

### move_base in ROSPy
- `cd tutorial_ws/src/`
- `catkin_create_pkg my_navigation roscpp rospy std_msgs actionlib`
- `cd ../`
- `catkin_make`
- `rospack profile`
- `cd src/my_navigation/src`
- `gedit my_navigation.py`
     - [my_navigation.py](https://github.com/RobotCitizens/ros-course-material/blob/main/code/lecture7/my_navigation.py)
- `chmod +x my_navigation.py`
- `gedit location.csv`
     - [location.csv](https://github.com/RobotCitizens/ros-course-material/blob/main/code/lecture7/location.csv)

- Run
     - Open Terminal
          - `roscore`

     - Open another Terminal
          - `roslaunch turtlebot3_gazebo turtlebot3_world.launch`

     - Open another Terminal
          - `roslaunch turtlebot3_navigation turtlebot3_navigation.launch map_file:=$HOME/map.yaml`

     - Open another Terminal
          - `rosrun my_navigation my_navigation.py`

### Find point in map
- `roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch`
- `rosrun tf2_tools echo.py map base_footprint`
- `gedit location.csv`
- `rosrun my_navigation my_navigation.py`


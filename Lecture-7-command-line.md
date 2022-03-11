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
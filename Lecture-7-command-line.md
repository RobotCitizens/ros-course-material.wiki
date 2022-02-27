## Navigation & Mapping command-line

### Mapping
- `sudo apt install ros-noetic-turtlebot3-slam ros-noetic-gmapping ros-noetic-map-server`

### Use SLAM with TurtleBot3 in Gazebo
- Open Terminal
     - `roscore`
- Open new Terminal
     - `roslaunch turtlebot3_gazebo turtlebot3_world.launch`
- Open new Terminal
     - `roslaunch turtlebot3_slam turtlebot3_slam.launch slam_methods:=gmapping`
- Open new Terminal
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

     - Open new Terminal
          - `roslaunch turtle_tf2 turtle_tf2_demo.launch`

     - Open new Terminal
          - `rviz`

### Use navigation with TurtleBot3 in Gazebo
- Installation
     - `sudo apt install ros-noetic-turtlebot3-navigation ros-noetic-dwa-local-planner`
- Run
     - `roslaunch turtlebot3_gazebo turtlebot3_world.launch`

## ROS TurtleSim command-line
### Installation
- `sudo apt install ros-noetic-gazebo-ros`
- `roslaunch gazebo_ros empty_world.launch`

### Spawn URDF by ROS
- `cd ~/tutorial_ws/src`
- `catkin_create_pkg tutorial_gazebo rospy roscpp std_msgs gazebo_msgs`
- `cd ../`
- `catkin_make`
- `rospack profile`
- `roscd tutorial_gazebo/`
- `mkdir urdf`
- `cd urdf/`
- `gedit simple_robot.urdf`
     - [simple_robot.urdf](https://github.com/RobotCitizens/ros-course-material/blob/main/code/lecture5/simple_robot.urdf)

- Open new terminal
     - `roscore`

- Open another terminal
     - `roslaunch gazebo_ros empty_world.launch`

- Open another terminal
     - `roscd tutorial_gazebo/urdf`
     - `rosrun gazebo_ros spawn_model -file simple_robot.urdf -urdf -model simple_robot`

- `rqt`
- `rossrv show gazebo_msgs/ApplyBodyWrench`
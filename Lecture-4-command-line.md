## ROS TurtleSim command-line
### Installation
- `sudo apt install ros-noetic-turtlesim`

### Run turtlesim_node
- Open new terminal
     - `roscore`

- Open another terminal
     - `rosrun turtlesim turtlesim_node`

- Open another terminal
     - `rostopic list`
     - `rostopic info /turtle1/cmd_vel`
     - `rostopic info /turtle1/pose`
     - `rosservice list`
     - `rosservice info /clear`
     - `rosservice info /kill`
     - `rosservice info /reset`
     - `rosservice info /spawn`
     - `rosservice info /turtle1/set_pen`
     - `rosservice info /turtle1/teleport_absolute`
     - `rosservice info /turtle1/teleport_relative`
     - `rosparam list`

### RQT
- `sudo apt install -y ros-noetic-rqt ros-noetic-rqt-common-plugins`
- `rqt`

### TurtleSim
- `rosparam set /turtlesim/background_r 255`

### Try it out!
- Open new terminal
     - `roscore`

- Open another terminal
     - `rosrun turtlesim turtlesim_node`

### Turtle teleop key
- Open new terminal
     - `roscore`

- Open another terminal
     - `rosrun turtlesim turtlesim_node`

- Open another terminal
     - `rosrun turtlesim turtle_teleop_key`

### TurtleSim with ROSPy
- `catkin_create_pkg turtlesim_test rospy std_msgs roscpp`
- `roscd turtlesim_test/src`
- `rostopic info /turtle1/cmd_vel`
- `rosmsg show geometry_msgs/Twist`
- `gedit copy_that.py`
     - [copy_that.py](https://github.com/RobotCitizens/ros-course-material/blob/main/code/lecture4/copy_that_step1.py)
- `chmod +x copy_that.py`

- Open new terminal
     - `roscore`

- Open another terminal
     - `rosrun turtlesim turtlesim_node`

- Open another terminal
     - `rosrun turtlesim turtle_teleop_key`

- Open another terminal
     - `rosrun turtlesim_test copy_that.py`

- `gedit copy_that.py`
     - [copy_that.py](https://github.com/RobotCitizens/ros-course-material/blob/main/code/lecture4/copy_that_step2.py)

- Go back to `rosrun turtlesim_test copy_that.py` terminal
     - `rosrun turtlesim_test copy_that.py`

- `rostopic info /turtle1/cmd_vel`
- `rosmsg show geometry_msgs/Twist`
- `gedit copy_that.py`
     - [copy_that.py](https://github.com/RobotCitizens/ros-course-material/blob/main/code/lecture4/copy_that_step3.py)
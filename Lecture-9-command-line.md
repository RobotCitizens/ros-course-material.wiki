## MoveIt

### Installation (Build from source)
- `rosdep update`
- `sudo apt update`
- `sudo apt dist-upgrade`
- `sudo apt install ros-noetic-catkin python3-catkin-tools python3-osrf-pycommon python3-wstool`
- `cd tutorial_ws/src`
- `wstool init .`
- `wstool merge -t . https://raw.githubusercontent.com/ros-planning/moveit/master/moveit.rosinstall`
- `wstool remove moveit_tutorials`
- `wstool remove panda_moveit_config`
- `wstool update -t .`
- `git clone https://github.com/ros-planning/moveit_tutorials.git -b master`
- `git clone https://github.com/ros-planning/panda_moveit_config.git -b noetic-devel`
- `rosdep install -y --from-paths . --ignore-src --rosdistro noetic`
- `cd ..`
- `catkin config --extend /opt/ros/${ROS_DISTRO} --cmake-args -DCMAKE_BUILD_TYPE=Release` _*Optional*_
- `catkin_make`
- `rospack profile`

### Installation (With apt)
- `sudo apt install ros-noetic-panda-moveit-config ros-noetic-moveit*`

### Test with RVIZ
- `roslaunch panda_moveit_config demo.launch`

### MoveIt setup assistant
- `cd tutorial_ws/src/`
- `git clone https://github.com/ros-industrial/kuka_experimental.git`
- `cd ..`
- `catkin_make`
- `roslaunch moveit_setup_assistant setup_assistant.launch`
- `cd tutorial_ws/`
- `catkin_make`
- `rospack profile`
- `roslaunch kuka_moveit demo.launch`

### MoveIt Commander Scripting
- `roslaunch panda_moveit_config demo.launch`
- `rosrun moveit_commander moveit_commander_cmdline.py`
     ```
     > use panda_arm 
     ```
     ```
     > current
     ```
     ```
     > rec c
     ```
     ```
     > c
     ```
     ```
     > goal = c
     ```
     ```
     > goal[0] = 0.2
     ```
     ```
     > go goal
     ```
     ```
     > goal[0] = 0.2
     ```
     ```
     > goal[1] = 0.2
     ```
     ```
     > plan goal
     ```
     ```
     > execute
     ```
     ```
     > quit
     ```

### Move Group Python Interface
- `roslaunch panda_moveit_config demo.launch`
- `rosrun moveit_tutorials move_group_python_interface_tutorial.py`

     [move_group_python_interface_tutorial.py](https://github.com/RobotCitizens/ros-course-material/blob/main/code/lecture9/move_group_python_interface_tutorial.py)

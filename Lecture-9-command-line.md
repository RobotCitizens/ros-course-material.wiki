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
- ``
- ``
- ``
- ``
- ``
- ``
- ``
- ``
- ``
- ``


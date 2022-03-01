## TurtleBot3 command-line

## Raspberry Pi command-line
### ROS installation
- `sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu buster main" > /etc/apt/sources.list.d/ros-noetic.list'`
- `sudo apt update`
- `sudo apt install curl`
- `curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -`
- `sudo apt update`
- `sudo apt install ros-noetic-desktop`
- `sudo apt install -y python-rosdep python-rosinstall-generator python-wstool python-rosinstall build-essential cmake`
- `sudo rosdep init`
- `rosdep update`

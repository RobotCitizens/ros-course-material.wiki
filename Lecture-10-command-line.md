## Outdoor environment

### Ardupilot [[Link](https://ardupilot.org/ardupilot/)]
- ArduRover : [Link](https://ardupilot.org/rover/index.html)

### Mission planner
- [Link](https://ardupilot.org/planner/docs/mission-planner-installation.html)

### AgriBot
- `cd ~/tutorial_ws/src`
- `git clone https://github.com/PRBonn/agribot`
- `cd ..`
- `sudo apt install ros-noetic-robot-localization`
- `catkin_make`
- `vim src/agribot/agribot_gazebo/launch/agribot_farm.launch`
     ```
      <param name="robot_description" command="rosrun xacro xacro '$(find agribot_control)/urdf/agribot.xacro'"/>
     ```
- `roslaunch agribot_gazebo agribot_farm.launch`
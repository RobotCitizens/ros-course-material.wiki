## Command-line Tutorial
- Open new terminal
     - `roscore`

- Open another terminal
     - `rostopic pub -r 10 /test std_msgs/String hello`

- Open new terminal
     - `rostopic list`
     - `rostopic hz /test`
     - `rostopic bw /test`
     - `rostopic echo /test`
     - `rostopic find std_msgs/String`
     - `rostopic info /test`
     - `rostopic type /test`

## Setup your workspace
- `echo 'source ~/tutorial_ws/devel/setup.bash' >> ~/.bashrc`
- `source ~/.bashrc`

## ROSPy tutorial (publisher)
- `roscd your_package/src`
- `gedit publisher.py`
- `chmod +x publisher.py`

## TEST publisher
- Open new terminal
     - `roscore`
- Open another terminal
     - `rostopic echo /chatter`
- Open another terminal
     - `rosrun your_package publisher.py`

## ROSPy tutorial (subscriber)
- `roscd your_package/src`
- `gedit subscriber.py`
- `chmod +x subscriber.py`

## TEST subscriber
- Open new terminal
     - `roscore`
- Open another terminal
     - `rosrun your_package subscriber.py`
- Open another terminal
     - `rosrun your_package publisher.py`

## Standard messages
- [wiki ROS std_msgs](http://wiki.ros.org/std_msgs)

## Custom messages
- `roscd your_package/`
- `mkdir msg/`
- `cd msg/`
- `gedit Data.msg`
- `cd ..`
- `gedit package.xml`  
     ```
     <build_depend>message_generation</build_depend>
     <exec_depend>message_runtime</exec_depend>
     ```
- `gedit CMakeLists.txt`
     ```
     find_package(catkin REQUIRED COMPONENTS
        roscpp
        rospy
        std_msgs
        message_generation
     )
     ```
     ```
     catkin_package(
     #  INCLUDE_DIRS include
     #  LIBRARIES your_package
     #  CATKIN_DEPENDS roscpp rospy std_msgs
     #  DEPENDS system_lib
        CATKIN_DEPENDS message_runtime
     )
     ```
     ```
     add_message_files(
       FILES
       Data.msg
     )
     ```
     ```
     generate_messages(
       DEPENDENCIES
       std_msgs
     )
     ```
- `cd ../..`
- `catkin_make`
- `rosmsg show your_package/Data`


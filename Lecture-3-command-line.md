## ROS services command-line
- `roscore`
- `rosservice list`
- `rosservice info /rosout/get_loggers`
- `rosservice node /rosout/get_loggers`
- `rosservice type /rosout/get_loggers`
- `rosservice find roscpp/GetLoggers`
- `rosservice uri /rosout/get_loggers`

## ROSPy Tutorial (server)
- `roscd your_package/src`
- `gedit server.py`
- `chmod +x server.py`

## TEST server
- Open new terminal
     - `roscore`

- Open another terminal
     - `rosrun your_package server.py`

- Open another terminal
     - `rosservice call /trigger "{}"`

## ROSPy Tutorial (client)
- `roscd your_package/src`
- `gedit client.py`
- `chmod +x client.py`

## TEST client
- Open new terminal
     - `roscore`

- Open another terminal
     - `rosrun your_package server.py`

- Open another terminal
     - `rosrun your_package client.py`

## ROS standard services
- [wiki ROS std_srvs](http://wiki.ros.org/std_srvs)

## Custom service
- `roscd your_package/`
- `mkdir srv/`
- `cd srv/`
- `gedit Sum.srv`
     ```
     int64 A
     int64 B
     ---
     int64 Sum
     ```
- `cd ..`
- `gedit CMakeLists.txt`
     ```
     add_service_files(
       FILES
       Sum.srv
     )
     ```
- `cd ../..`
- `catkin_make`
- `rossrv show your_package/Sum`
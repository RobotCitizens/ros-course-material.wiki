## ROS OpenCV integration for image processing

### Install python OpenCV
- `sudo apt update`
- `sudo apt install python3-pip`
- `pip3 install opencv-python`

### OpenCV in python
- `cd ~/tutorial_ws/src/`
- `catkin_create_pkg my_ros_opencv rospy std_msgs sensor_msgs`
- `cd ..`
- `catkin_make`
- `rospack profile`
- `cd src/my_ros_opencv/src/`
- `gedit test_opencv.py`
     ``` 
     #!/usr/bin/env python3

     import cv2
     print(cv2.__file__)
     ```
- `python3 test_opencv.py`

### Send data to ROS
- `roscd my_ros_opencv`
- `mkdir vdo`
- `cd vdo`
- `wget https://github.com/RobotCitizens/ros-course-material/raw/main/file/promote.mp4`
- `cd ../src`
- `gedit send_to_ros.py`
     - [send_to_ros.py](https://github.com/RobotCitizens/ros-course-material/blob/main/code/lecture8/send_to_ros.py)
- `chmod +x send_to_ros.py`
- Open Terminal
     - `roscore`
- Open another Terminal
     - `rqt_image_view`
- Open another Terminal
     - `rosrun my_ros_opencv send_to_ros.py`
- `gedit my_face_detect_opencv_ros.py`
     - [my_face_detect_opencv_ros.py](https://github.com/RobotCitizens/ros-course-material/blob/main/code/lecture8/my_face_detect_opencv_ros.py)
- `chmod +x my_face_detect_opencv_ros.py`
- `rosrun my_ros_opencv my_face_detect_opencv_ros.py`

### Receive data from ROS
- `gedit get_image.py`
     - [get_image.py](https://github.com/RobotCitizens/ros-course-material/blob/main/code/lecture8/get_image.py)
- `chmod +x get_image.py`
- Open Terminal
     - `roscore`
- Open another Terminal
     - `rosrun my_ros_opencv my_face_detect_opencv_ros.py`
- Open another Terminal
     - `rosrun my_ros_opencv get_image.py`

### OpenCV DNN with DarkNet
- `sudo apt install python3-pip` _(*optional)_
- `pip3 install imutils`
- `roscd my_ros_opencv`
- `mkdir yolo`
- `cd yolo`
- `wget https://gitlab.com/nptttn/file-sharing/-/raw/main/hand-yolov3-tiny.cfg`
- `wget https://gitlab.com/nptttn/file-sharing/-/raw/main/hand-yolov3-tiny_last.weights`
- `cd ../src`
- `gedit opencv_dnn.py`
     - [opencv_dnn.py](https://gitlab.com/nptttn/file-sharing/-/raw/main/opencv_dnn.py)
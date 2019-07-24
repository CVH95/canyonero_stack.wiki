# 5.1. Set up ROS drivers.

To get the robot's drivers, it is mandatory to have installed first all the requirements in [this page](https://github.com/CVH95/Canyonero/wiki/ROS-on-Raspberry-Pi), as well as the [main software package of Canyonero](https://github.com/CVH95/Canyonero/wiki/Basic-Commands). If it was completed, the main C++ shared libraries will be in `~/Workspace/Canyonero/code/libs/*.so`, and the catkin workspace should have been installed in `~/ros_catkin_ws`.

Then, to install the drivers just:

```sh
# Download
$ cd ~/ros_catkin_ws/src/
$ git clone https://github.com/CVH95/Canyonero_ROS_drivers.git

# Install
$ cd ../ # Back to ~/ros_catkin_ws/
$ sudo ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release --install-space /opt/ros/kinetic --pkg canyonero_ros_drivers
```

If the paths were changed, it is necessary to change them in the **CMakeLists.txt** of **canyonero\_ROS\_drivers**, in the **_target\_link\_libraries()_** command:

```cmake
## C++ executable: canyonero_ros_drivers_node
add_executable(canyonero_ros_drivers_node src/ros_drivers.cpp)
target_link_libraries(canyonero_ros_drivers_node
   ${catkin_LIBRARIES}
   ${OpenCV_LIBRARIES}
   realRosClass
   /home/pi/Workspace/Canyonero/code/libs/libgpioControl.so
   /home/pi/Workspace/Canyonero/code/libs/libcamera_driver.so
   ${wiringPi_LIB}
   ncurses
)
``` 

# 5.2. ROS Network.

## 5.2.1. Network configuration: 

We have to export ROS IPs, hostnames and MASTER URI for robot and remote laptop.

## 5.2.2. ROS network diagram:

# 5.3. ROS control.

## 5.3.1. Example: Keyboard remote control.

### A. Download and install the controller pkg:

```sh
$ cd catkin_ws/src/
$ git clone https://github.com/CVH95/Canyonero_ROS_controller.git
$ cd ../ # Back to ~/catkin_ws/
$ catkin_make
```

### B. Access the robot from the laptop by:

```sh
$ ssh pi@192.168.1.100
```

### C. On the robot side:

Set up the network as described in **5.2.** Then, from one terminal launch **roscore**:

```sh
$ roscore
```
Check out on the message that ROS_MASTER_URI and ROS_IP have been correctly exported. Then, from another terminal run the drivers:

```sh
$ cd ~/ros_catkin_ws/devel_isolated/canyonero_ros_drivers/lib/canyonero_ros_drivers/
$ ./canyonero_ros_drivers_node
```

### D. On the laptop side:

After **exporting** the MASTER URI:

```sh 
$ rosrun canyonero_ros_controller canyonero_ros_controller_node
```

### E. RQT graph:

If you launch the RQT graph in another terminal you should be able to see the network:

```sh
$ rosrun rqt_graph rqt_graph
```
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

First of all, Check the IP address of both machines with:

```sh
$ hostname -I # or, alternatively, use ifconfig
```

In this case, the robot has IP 192.168.1.100 and the laptop 192.168.1.105.

To connect via WiFi we have to export ROS IPs, hostnames and MASTER URI for the robot and remote laptop. To do so let's start from the **Raspberry Pi**. Add both IP addresses to the known host files:

```sh
$ sudo vim /etc/hosts

# Add the following lines
192.168.1.100   canyonero
192.168.1.105   ulaptop


# Check connection:
$ ping canyonero
$ ping ulaptop
```

Then, **open a terminal in the Pi** and type:

```sh
$ export ROS_HOSTNAME=canyonero
$ export ROS_MASTER_URI=http://canyonero:11311
```

And finally, launch `$ roscore`.

Now, in the **laptop:**

To connect to the new ROS MASTER, open a terminal in the laptop and, as before, add the two IP address  to the known hosts file:

```sh
$ sudo vim /etc/hosts

# Add the following lines
```sh
$ sudo vim /etc/hosts

# Add the following lines
192.168.1.105   ulaptop
192.168.1.100   canyonero

# Check connection:
$ ping ulaptop
$ ping canyonero
```

Now, export the master (which is the robot's IP address) and the laptop's hostname:

```sh
$ export ROS_HOSTNAME=ulaptop
$ export ROS_MASTER_URI=http://canyonero:11311
```

Finally, check if it is possible to see the list of active ROS topics:

```sh
$ rostopic list

/rosout
/rosout_agg
```

## 5.2.2. ROS network diagram:

![network](https://github.com/CVH95/Canyonero/blob/master/docs/rosgraph_working_3.png)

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
Check out on the message that ROS_MASTER_URI and ROS_IP have been correctly exported. Then, launch two terminals and run the drivers:

 - T1 (GPIO):

```sh
$ cd ~/ros_catkin_ws/devel_isolated/canyonero_ros_drivers/lib/canyonero_ros_drivers/
$ ./canyonero_ros_driver_node
```

 - T2 (Camera):

```sh
$ cd ~/ros_catkin_ws/devel_isolated/canyonero_ros_drivers/lib/canyonero_ros_drivers/
$ ./canyonero_ros_live_node
```

Since they were built isolated they need to be ran separated. In order to make it easier, it is possible to create _aliases_ for these commands:

```sh
$ sudo vim ~/.basrch

# Add the following lines at the end:
alias canyonero_master='export ROS_HOSTNAME=ulaptop && export ROS_MASTER_URI=http://canyonero:11311'
alias canyonero_ros_gpioDriver='cd ~/ros_catkin_ws/devel_isolated/canyonero_ros_drivers/lib/canyonero_ros_drivers && ./canyonero_ros_driver_node'
alias canyonero_ros_camera='cd ~/ros_catkin_ws/devel_isolated/canyonero_ros_drivers/lib/canyonero_ros_drivers && ./canyonero_ros_live_node'
```

**Alternatively**, to run everything on one command use:

```sh
$ cd ros_catkin_ws/src/canyonero_ros_drivers/
$ sudo chmod 777 run.sh
$ run.sh
```

Which will run `$ roscore` automatically and launch new terminals to run the nodes (check out the requirements because _gnome-terminal_ is needed).

If using the _run.sh_ script, after finishing the node you need to kill ROS processes:

```sh
$ killall -9 roscore
$ killall -9 rosmaster
```

### D. On the laptop side:

After **exporting** the MASTER URI:

```sh 
$ roslaunch canyonero_ros_controller canyonero_ros_controller.launch
```

### E. RQT graph:

If you launch the RQT graph in another terminal you should be able to see the network:

```sh
$ rosrun rqt_graph rqt_graph
```

![Screenshot](https://github.com/CVH95/Canyonero_ROS_controller/blob/master/doc/ROS_controller_v1.png)

ROS keyboard controller (v1.0)
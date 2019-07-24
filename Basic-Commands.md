# 3.1. Installing Software

After installing all the requirements in the [previous page](https://github.com/CVH95/Canyonero/wiki/ROS-on-Raspberry-Pi), get the robot's main software. To do so, use the following commands on the raspberry pi (assuming it is Raspbian Stretch):

```sh
# Download source
$ mkdir ~/Workspace
$ cd ~/Workspace/
$ git clone https://github.com/CVH95/Canyonero

# Install C++ Source
$ cd Canyonero/code/
$ mkdir build bin libs
$ cd build/
$ cmake ../
$ make
```

Installation of ROS packages is addressed on the [next page](https://github.com/CVH95/Canyonero/wiki/ROS-Network).

# 3.2. Handling RPi GPIO Ports.

## 3.2.1. Motor pins.

## 3.2.2. Sensor pins.

# 3.3. Video Stream.
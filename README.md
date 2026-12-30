# Pepper navigation

This repository builds on **SPARC**, the Pepper robotics project originally hosted at `ami-lab/sparc`. The [preserved SPARC source](https://github.com/maryamkameli/Pepper-Navigation/tree/29724f55262438ba026fa559e6fc104892dfd715) contains the earlier ROS workspace and documentation. The [SPARC documentation credits](docs/conf.py) name Stefania Ghita, Alexandru Gavril, Miruna Barbu, Andrei Nica, Mihai Trascau and Alexandru Sorici.

For the [navigation paper](https://doi.org/10.1109/CSCI58124.2022.00309), we integrated a 360° LiDAR with Pepper and ran navigation on a Jetson Nano. The instructions below are adapted from SPARC. The MIT notice in this repository covers only my own contributions. See [LICENSE](LICENSE) for the scope of that notice.

# Hardware:
- Jetson NANO should be plugged in the power bank
- Make sure the battery is fully charged
- The Lidar should be connected to the RP
- The RP should be in the same network as the PC running the Neural Nets

# How to start the RPLidarNode on the RPi
On the Master PC:
- roscore

On the RPi:
- SSH pi@<lidar_ip> (192.168.0.180)
  - If the IP doesn't work, please plug a monitor inside the RPi to find out the IP
- check the open_lidar.sh script and ensure the IP matches the MASTER_IP (export ROS_MASTER_URI=http://<master_pc_ip>:11311)
- cd /home/pi/ros_catkin_ws/ && ./open_lidar.sh

# How to start the Hector_SLAM module
Prerequisites:
- RPLidarNode is running
- Pepper is turned on and fully functional

On the Master PC:
- cd /home/<user>/catkin_ws 

- If you want to start mapping from scratch ./run_slam.sh
- If you want to use the saved map ./run_slam_saved.sh (Make sure that Pepper starts from the initial position)

- rviz will start and you should see the map, laser scans and Pepper

# How to run the navigation (move_base) module
Prerequisites: 
- Have the Hector_SLAM up and running

On the Master PC:
- cd /home//catkin_ws
- Run ./run_navigation.sh 

<i>The configuration files can be found in <catkin_ws>/src/pepper_sparc/nav_conf</i>

Most useful parameters:
- costmap_common_params:
  - robot_radius(0.4) = the estimated radius of the robot base
  - inflation_radius(0.35) = the radius of the occupied cells in the grid

# How to use the speech recognition module
Prerequisites:
- Plug in the microphone inside the <b>external</b> audio card
- Start roscore on the machine running the publisher or make sure you have set the ROS_MASTER_URI before

On the machine you are running the speech recognition:
- python run_nlp.py
  - this will run a ros node publishing the detected speech on <b>speech_text</b> topic

# How to run the system
Prerequisites:
- Make sure every equipment is plugged in and functional Pepper

- python main.py

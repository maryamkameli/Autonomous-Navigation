# Improved Navigation for Social Robots Through Process Offloading

[Paper · CSCI 2022](https://doi.org/10.1109/CSCI58124.2022.00309)  
Maryam Kameli, Thomas Zurales and Arshia Khan · University of Minnesota Duluth

## Credit to SPARC

Our starting point was **SPARC**, the Pepper robotics project at University Politehnica of Bucharest, originally hosted at `ami-lab/sparc`. The [preserved source](https://github.com/maryamkameli/Pepper-Navigation/tree/29724f55262438ba026fa559e6fc104892dfd715) predates this paper. The [documentation](docs/conf.py) credits Stefania Ghita, Alexandru Gavril, Miruna Barbu, Andrei Nica, Mihai Trascau and Alexandru Sorici.

The ROS workspace includes SPARC's code, launch infrastructure and documentation. In a comparison with the revision linked above, 69 of 108 files had identical contents. A difference between files does not establish original authorship.

## What I worked on

I integrated a 360° LiDAR with Pepper and moved mapping, localization and path planning to an NVIDIA Jetson Nano. We used the laser scans to build a map, then used that map to localize the robot as it moved.

The deployment changes are concentrated in three parts of [pepper_ros](master_catkin_ws/src/pepper_ros):

- [Maps](master_catkin_ws/src/pepper_ros/maps) include the Multicultural Center occupancy grid and its map metadata.
- [Launch files](master_catkin_ws/src/pepper_ros/launch) connect the mapping, localization and navigation nodes.
- [Navigation settings](master_catkin_ws/src/pepper_ros/nav_conf) configure the costmaps and motion planners.

These are adaptations for our setup. The underlying SPARC project, ROS packages, and third-party algorithms belong to their respective authors. I do not claim ownership of that work or grant a repository-wide license. The files document our research configuration and include machine-specific paths.

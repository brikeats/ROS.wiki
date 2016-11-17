Install gazebo as per [this page](http://gazebosim.org/tutorials?tut=ros_installing&cat=connect_ros).

Given that I already have a URDF description for ROS, [this description](https://github.com/ros-simulation/gazebo_ros_demos) is useful.

Download models [from here](https://bitbucket.org/osrf/gazebo_models/downloads) and put in `~/.gazebo/models`. A good indoor model can then be launched with `roslaunch gazebo_ros willowgarage_world.launch`.
~~The freiburg group's didn't work, so I'm going with [this one](https://github.com/felixendres/rgbdslam_v2). From `workspace/src` do `git clone https://github.com/felixendres/rgbdslam_v2.git`, `source devel/setup.bash`, `rosdep install rgbdslam`, `sudo apt install ros-kinetic-libg2o`, and, from the workspace directory, `catkin_make`. Note that although the git repo is named rgbdslam_v2, the ROS package name is `rgbslam`. Still geting an error while compiling `rgbdslam_v2`. Fixed the cmake file `rgbdslam_v2/CMakeLists.txt` by adding a line like set `(CMAKE_CXX_STANDARD 11)` near the top.~~ It finally build okay, then `roslaunch openni_launch openni.launch` and `rosrun rgbdslam rgbdslam` segfaulted. Oh well.

### Laptop Setup

I was getting some weird vtk errors when I tried to build the workspace, `sudo apt install python-vtk`. Fixed it. `sudo apt-get install ros-kinetic-ar-track-alvar` `sudo apt-get install ros-kinetic-image-geometry` are dependencies of `marker_viz`. [TODO: put this in the cmake file.] 

Apparently, rqt doesn't come with the image viewer, `sudo apt install ros-kinetic-rqt-image-view` 


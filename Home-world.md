Welcome to the cisst_ros_integration wiki!

## About
cisst-ros is a ROS stack that provides a bridge for a cisst component to communicate with other ROS nodes. This tutorial covers build process, setup bridge and provides an example.

2 Download and Build

The cisst/saw repository also contains code to build a few ROS packages. The rough steps are:

Create a ros workspace if you don't already have one (see  http://www.ros.org/wiki/ROS/Tutorials/InstallingandConfiguringROSEnvironment)
Checkout the cisst/trunk code in your workspace (e.g. ros-workspace/cisst/trunk)
roscd
mkdir cisst
cd cisst
svn co https://svn.lcsr.jhu.edu/cisst/trunk
... configure and build cisst/saw as described in the first section
You can now build the sawROS bridge component:
roscd sawROS
make
The initial build will fail as it can't find cisst, so you'll have to go in the build subdirectory and run CMake (ccmake) and set the cisst directory.
Once the sawROS bridge has been compiled, you can compile and use the examples modified to publish data using ROS topics.
roscd sawRobotIOQtConsole
3 Setup your first
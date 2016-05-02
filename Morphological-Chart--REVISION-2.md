#Morphological Chart  REVISION 2

**Revision 2** is when we have choosen solutions from morphological chart, and now we have to combine and revise the choice based on there other important characteristics while keeping whole system in mind, instead of only the function in previous step.

###Obstacle detection and surrounding sensing 
__Rp lidar 360°__ - is preferred as the Lidar than IR and PROXIMITY sensor because  A laser scanner development kit with omnidirectional laser scan,it works on the principle  of laser triangular whose speed is very high, it is the ideal sensor for robot localization, mapping & obstacle detection and safety ,it has the range of 6 meters ,1 degree angular resolution,5v power supply.

###Orientation 
__IMU__ - IMU is used because it consist of 4 sensors i.e ADXL345 digital accelerometer ,HMC5883L digital compass, L3G4200D gyroscope and BMP085  digital barometer which gives the sensor 10DOF , there are built in   regulator and logic converter to support  3.3V/5.0V microcontrollers, 12C digital interface,The sensor is very compact too.

###Signal receiving
__Intel NUC__ - Intel NUC is a compact mini computer with full-size computing power, lots of I/O ports ,IR receiver and with a smaller footprint than a wireless modem, the Intel NUC with the 4th generation Intel Core i5 processor  It also includes Intel Rapid Start Technology, ensuring you are quickly up and running, and Intel Smart Connect Technology to keep you up to date at all times.

###Generating maps
__OpenSLAM GMapping__ - The gmapping package provides laser-based SLAM (Simultaneous Localization and Mapping), as a ROS node called slam_gmapping. Using slam_gmapping, you can create a 2-D occupancy grid map (like a building floorplan) from laser and pose data collected by a mobile robot.

###Localization
__AMCL__ - amcl is a probabilistic localization system for a robot moving in 2D. It implements the adaptive (or KLD-sampling) Monte Carlo localization approach (as described by Dieter Fox), which uses a particle filter to track the pose of a robot against a known map.

###Managing Whole System
__ROS__ - The Robot Operating System (ROS) is a flexible framework for writing robot software. It is a collection of tools, libraries, and conventions that aim to simplify the task of creating complex and robust robot behavior across a wide variety of robotic platforms.

###Power conditioning
__Battery Eliminator circuit__ - UBEC: Universal battery eliminator circuit is an electronic circuit designed to deliver electrical power to other circuitry without the need for multiple batteries.

[Next >> Industrial Standards Used](https://github.com/prajankya/Lidar-Robot/wiki/Industrial%20Standards%20used)
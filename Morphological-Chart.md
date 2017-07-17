# Morphological Chart

Every function in _Functional Analysis_ are analyzed with possible solutions and collected in this Morphological Chart.

### Sensing

Sub function|Solution-1|Solution-2 | Solution-3 | Reason to choose
------|----|-----|------|----------
Surrounding Sensing | __Lidar__ | Kinect | Image Processing | More accurate and less processing required to get a 2D map.
Obstacle Detection | Tactile Sensor | __Lidar__ | Proximity | Lidar is accurate with same sensor for surrounding, hence decreasing individual sensor cost
Orientation | Gyroscope | Magnetometer | __IMU__ | IMU contains all three sensors as Accelerometer, magnetometer and gyroscope. We get better combined output with sensor fusion
Odometry | __Castor Radial Sensor__ | Optical Flow Sensors | Rotary Encoder | This sensor is perfect for measuring Radius and Theta values, and more reliable and accurate than others

### Processing

Sub function|Solution 1|Solution-2 | Solution-3 | Reason to choose
------|----|-----|------|----------
Signal  Receiving | Atmel | __Intel NUC__ | Raspberry Pi | It is a complete intel x86 CPU, making it much more powerful, with ram and wifi and Hard-disk.
Generating Maps | Global Planner | Hector Mapping | __OpenSLAM GMapping__ | Open slam is much more versatile and works well with Laser based sensors(Lidar)
Localization | __AMCL__ | Hector Localization | MRPT Localization | Advanced Monte Carlo Localization works well with Gmapping based Maps and also gets much more accurate results.
Managing Whole System | Player-Stage | Custom Program | __ROS__ | ROS has many advantages over others
Storage | Cloud | __Hard Drives__ | SD Card | Hard drives are much more robust to use and widely popular because of there performance
Communication | __Wireless__ | Wired ||Wireless is better for larger area
Communication to Remote GUI | RF | IR | __WIFI__ | Wireless communication with wifi is robust and long range
Power conditioning | Transformer filter circuit | __Battery Eliminator circuit__ | Linear regulator circuit | UBEC is plug in circuit with very few loss, compared to other methods

### Locomotion

Sub function|Solution 1|Solution-2 | Solution-3 | Reason to choose
------|----|-----|------|----------
Receiving commands | __Arduino__ | Microprocessor | FPGA | It is very easy to use and works well with other circuits(Have 5v I/O and Protection on every pin)
Amplifying | H-bridge | Relay operated | __Motor driver__ | It is a compact module specifically made for this very purpose.
Converting electrical to Mechanical | solenoid | __Motor__ || Motor is Powerful and rotary, hence better than solenoid


### Rigidity

Sub function|Solution 1|Solution-2 | Solution-3 | Reason to choose
------|----|-----|------|----------
Between motor and base | L Clamp | __C Clamp__ | Screw and Nuts | C clamps are holding motor as well as base plate together
Between  two acrylic sheet | __C Clamp__ | Screws and Nuts | Studs and screws | C clamps are holding both plates and Motors as said above


After this, we revise all the solutions to combine and integrate in one.

[Next >> Morphological Chart Revision 2](https://github.com/prajankya/Lidar-Robot/wiki/Morphological-Chart--REVISION-2)
#Standards Framework

## Mechanical

### Base Bot
Base Bot is manufactured by following  SI unit standard. Model of bot is done in solid works in SI standards measurement . The fabrication of the bot is done in CNC milling by using standard G-code and M-code.

### Castor universal feedback
Fabrication of castor universal feedback is done in lathe machine using standard metric measurements,and CNC milling by using standard G-code and M-code.

## Programming


### REP 105

This REP specifies naming conventions and semantic meaning for coordinate frames of mobile platforms used with ROS.  
This is the standard used in REP 105

    map --> odom --> base_link
In words it means:  
The map frame is the parent of odom, and odom is the parent of base_link. Although intuition would say that both map and odom should be attached to base_link, this is not allowed because each frame can only have one parent.


### REP 103
This REP provides a reference for the units and coordinate conventions used within ROS.


### UNITS
We have chosen to standardize on SI units. These units are the most consistent international standard. SI units are maintained by Bureau International des Poids et Mesures.There is good documentation on Wikipedia for International System Of Units

### Base Units
These are the base units which are commonly used

QUANTITY|UNIT
--------|-----
length|meter
mass|kilogram
time|second
current|ampere

###Derived Units
SI defines seven base units and many derived units. If you are not using SI base units, you should use SI-derived units.
Good documentation can be found on Wikipedia about SI derived units  

Commonly used SI-derived units in ROS are:

QUANTITY|UNIT
--------|-----
angle|radian
frequency|hertz
force|newton
power|watt
voltage|volt
temperature|celsius
magnetism|tesla

### Coordinate Frame Conventions
All coordinate frames should follow these conventions.

### Chirality
All systems are right handed. This means they comply with the right hand rule.

### Axis Orientation
In relation to a body the standard is:  
- x forward  
- y left  
- z up

For short-range Cartesian representations of geographic locations, use the east north up (ENU) convention:  
* X east  
* Y north  
* Z up

To avoid precision problems with large float32 values, it is recommended to choose a nearby origin such as your system's starting position.

### Suffix Frames
In the case of cameras, there is often a second frame defined with a "_optical" suffix. This uses a slightly different convention:  
* z forward  
* x right  
* y down

For outdoor systems where it is desireable to work under the north east down (NED) convention, define an appropriately transformed secondary frame with the "_ned" suffix:  
* X north  
* Y east  
* Z down

### Rotation Representation
There are many ways to represent rotations. The preferred order is listed below, along with rationale.  
1 quaternion
* Compact representation
* No singularities

2 rotation matrix
* No singularities

3 fixed axis roll, pitch, yaw about X, Y, Z axes respectively
* No ambiguity on order
* Used for angular velocities

4 euler angles yaw, pitch, and roll about Z, Y, X axes respectively
* Euler angles are generally discouraged due to having 24 'valid' conventions with different domains using different conventions by default.

By the right hand rule, the yaw component of orientation increases as the child frame rotates counter-clockwise, and for geographic poses, yaw is zero when pointing east.

This requires special mention only because it differs from a traditional compass bearing, which is zero when pointing north and increments clockwise. Hardware drivers should make the appropriate transformations before publishing standard ROS messages.

### Covariance Representation

Linear

    float64[9] linear_acceleration_covariance # 3x3 row major matrix in x, y, z order

Angular

    float64[9] angular_velocity_covariance # 3x3 row major matrix about x, y, z order with fixed axes

Six Dimensional

    # Row-major representation of the 6x6 covariance matrix
    # The orientation parameters use a fixed-axis representation.
    # In order, the parameters are:
    # (x, y, z, rotation about X axis, rotation about Y axis, rotation about Z axis)

[Next >> Performance Specification](https://github.com/prajankya/Lidar-Robot/wiki/Performance-specification)
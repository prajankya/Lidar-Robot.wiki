#Mechanical

##Base Bot
Base Bot is manufactured by following  SI unit standard. Model of bot is done in solid works in SI standards measurement . The fabrication of the bot is done in CNC milling by using standard G-code and M-code.

##Castrol universal feedback
Fabrication of castrol universal feedback is done in lathe machine using standard metric measurements,and CNC milling by using standard G-code and M-code.

#Programing


##REP 105

This REP specifies naming conventions and semantic meaning for coordinate frames of mobile platforms used with ROS.  
This is the standard used in REP 105

    map --> odom --> base_link
In words it means:  
The map frame is the parent of odom, and odom is the parent of base_link. Although intuition would say that both map and odom should be attached to base_link, this is not allowed because each frame can only have one parent.


##REP 103
This REP provides a reference for the units and coordinate conventions used within ROS.


###UNITS
We have chosen to standardize on SI units. These units are the most consistent international standard. SI units are maintained by Bureau International des Poids et Mesures.There is good documentation on Wikipedia for International System Of Units

###Base Units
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


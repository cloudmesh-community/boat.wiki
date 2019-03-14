## Hardware
* [[Navio2|https://emlid.com/navio/]]

Navio2 is a hardware shield that attaches to a Raspberry Pi.  It provides the sensors (gyroscope, GPS, barometer), radio interfaces and servo interfaces needed to build an autonomous device.

## Current Software Status
Ardupilot (Emlid image 2019-02-27)
Note: the 3.5 custom binary was tried, and while it was nice to have the rudder Arming, there appears to be a bug that shuts off the status OLED; hence the downgrade to 3.4.2

The configuration is ArduRover (2.4.2).  By lowering the servo midpoint, we are able to fake out non-reversing servo/motors and have functional differential thrust.

## Software
* [[ArduPilot|http://ardupilot.org/]]
* [[Ardupilot Plane Settings|Ardupilot_Configuration]]
* [[Ardupilot Rover Settings|Ardupilot_Rover_Configuration]]

Ardupilot is the software that runs on the Raspberry Pi, taking information from the sensors and controlling the motors and servos.  Ardupilot comes in three 'flavors':
* Arduplane - for fixed wing aircraft
* Arducopter - for helicopters and quad-copters (drones)
* Ardurover - for land vehicles

If you can use the stock version, and possibly not the latest version; the Emlid image is the easiest way to go.
* [[Image|https://docs.emlid.com/navio2/common/ardupilot/configuring-raspberry-pi/]]
* [[Setup|https://docs.emlid.com/navio2/common/ardupilot/installation-and-running/]]

For custom binaries, use the following documentation:
* [[Binary Install|https://docs.emlid.com/navio2/common/ardupilot/installation-and-running/#launching-a-custom-ardupilot-binary]]

At this time (2/2019) I am shifting from working with Arduplane to Rover.  Hopefully the [[3.5 version|https://discuss.ardupilot.org/t/differential-thrust/31033/4]] has non-reversing motors for the Rover, which will meet our needs and avoid the complexities of plane logic.  The binary install has been used.

Make sure to enable the [[SiK radio|SiK_Radio_Config]] correctly.

We have chosen to go with Arduplane, since it allows for differential thrust (directional control via changing the speed of different motors).  This power architecture was chosen before the software, and drove the software decision.  The difficulty of this decision is that Arduplane makes numerous assumptions (ie: a plane cannot safely stop moving while flying at altitude) that are not valid for a boat.  This requires a significant amount of parameter changes to override 'failsafe' features so the autopilot continues to function for our conditions.
Ardurover already has a 'boat' mode, but Ardurover assumes features of a car: primarily reversible motors (which we do not have) and the use of 'skid steer'.  This would be a simpler software option, but require a major change to the current hardware (ie, [[trolling motors|http://ardupilot.org/rover/docs/trolling-motor.html]] a bigger boat).
 
* [[Mission Planner|http://ardupilot.org/planner/index.html]] Ground Station

Mission Planner software runs on a PC (or cell phone) and interacts with Ardupilot.  This is the 'interface' for setting up Ardupilot and creating missions.
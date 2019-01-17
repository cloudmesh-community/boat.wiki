## Hardware
* [[Navio2|https://emlid.com/navio/]]

Navio2 is a hardware shield that attaches to a Raspberry Pi.  It provides the sensors (gyroscope, GPS, barometer), radio interfaces and servo interfaces needed to build an autonomous device.
## Software
* [[ArduPilot|http://ardupilot.org/]]
* [[Ardupilot settings|Ardupilot_Configuration]]

Ardupilot is the software that runs on the Raspberry Pi, taking information from the sensors and controlling the motors and servos.  Ardupilot comes in three 'flavors':
* Arduplane - for fixed wing aircraft
* Arducopter - for helicopters and quad-copters (drones)
* Ardurover - for land vehicles

We have chosen to go with Arduplane, since it allows for differential thrust (directional control via changing the speed of different motors).  This power architecture was chosen before the software, and drove the software decision.  The difficulty of this decision is that Arduplane makes numerous assumptions (ie: a plane cannot safely stop moving while flying at altitude) that are not valid for a boat.  This requires a significant amount of parameter changes to override 'failsafe' features so the autopilot continues to function for our conditions.
Ardurover already has a 'boat' mode, but Ardurover assumes features of a car: primarily reversible motors (which we do not have) and the use of 'skid steer'.  This would be a simpler software option, but require a major change to the current hardware (ie, trolling motors a bigger boat).
 
* [[Mission Planner|http://ardupilot.org/planner/index.html]] Ground Station

Mission Planner software runs on a PC (or cell phone) and interacts with Ardupilot.  This is the 'interface' for setting up Ardupilot and creating missions.
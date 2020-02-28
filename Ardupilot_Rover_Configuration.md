## Ardupilot Parameters
These can be set from the prameter list, but it is easier to modify them through the setup screens.

Arming is initially enabled for any condition (since don't have GPS reception in the building).
This should be changed for the field so that GPS is required before arming.
ARMING_CHECK,0
ARMING_MIS_ITEMS,0
ARMING_REQUIRE,1
ARMING_RUDDER,2

This indicates a boat - only changes the display icon
FRAME_CLASS,2

Mode is the setting for the rotary switch
0=Manual
MODE1,0
MODE2,0
MODE3,11
MODE4,11
MODE5,10
MODE6,10

Servo
73 = Left Skid steer motor
70 = Throttle
74 = Right Skid steer motor
Trim = Min gets around the reversing function
SERVO1_FUNCTION,73
SERVO1_MAX,1900
SERVO1_MIN,1100
SERVO1_REVERSED,0
SERVO1_TRIM,1100

SERVO2_FUNCTION,70
SERVO2_MAX,1900
SERVO2_MIN,1100
SERVO2_REVERSED,0
SERVO2_TRIM,1100

SERVO3_FUNCTION,74
SERVO3_MAX,1900
SERVO3_MIN,1100
SERVO3_REVERSED,0
SERVO3_TRIM,1100

RC5_OPTION = 41 - This allows the "Gear" switch to ARM or DISARM the motors.  Low (0) is Armed, High (1) is Disarmed.


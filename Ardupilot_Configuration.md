# Modification to the Arduplane Parameters
Arduplane is highly configurable through an extensive list of parameters.  The following are the changes that were made to customize the software for our needs.

## Normal calibrations
* It is assumed that normal setup has been done for the compass
* SiK Radio has been configured

## Custom Configuration
* Motors have been set up for differential thrust
  * SERVO1_FUNCTION = 73 (Throttle Left)
  * SERVO2_FUNCTION = 74 (Throttle Right)
  * SERVO3_FUNCTION = 70 (Throttle)

## Arming Checks
Arming is the supplying of power to the motor system.  When the Raspberry Pi is first powered up, the software, sensors and radios are started; but for safety, the propellers cannot move.  Normally there are a number of features that must be operating within parameters before the motors can be powered up:
* Battery level
* Compass calibration within parameters
* GPS fix

## Fail-Safe
Fail Safe features are designed to protect the plane from damage when something goes wrong, to help it:
* Recover and return to the mission
* Return to a safe location (return to home, loiter in place)
* Minimize damage (emergency landing)

Many assumptions are not valid for a boat:
* It can travel without a 'minimum altitude'
* It can stop moving at any time and not fall out of the sky
* Generally conditions of altitude and attitude (banking) are not needed for directional control.

The following parameter changes were made:
* ARMING_CHECK = 0 (none) - May be changed when no longer testing
* ARMING_REQUIRED = 1 (use Rudder or GCS for Arming/Disarming)
* ARMING_RUDDER = 2 (use rudder control to Arm or Disarm)
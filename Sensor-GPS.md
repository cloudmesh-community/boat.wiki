# GPS
There are two GPS units on the boat, one built into the autopilot, and a second with the sensors.
The sensor GPS is a USB 'puck' that provides time synchronization as well as location data.
We are using the NMEA 0183 standard rather than the NMEA 2000.  NMEA 2000 is a CAN bus architecture which has binary messages and is proprietary.  This is the standard network bus used for cars, tractors and many other sensor networks, but requires a special 'bridge' between the CAN network and a Raspberry.  The older NMEA 0183 standard has ASCII messages and runs on a serial bus - so it is a native fit for the Raspberry.  USB pucks are all implemented with 0183.

We are capturing the 'RMS' sentences, which have both timestamp, latitude and longitude.  The GPS sends a message about once a second.

## Resources
* [[NMEA|https://en.wikipedia.org/wiki/NMEA_0183]] (National Marine Electronic Association)
* [[Article|http://esr.ibiblio.org/?p=801]] on GPS issues
* [[Another rant|http://esr.ibiblio.org/?p=2816]]
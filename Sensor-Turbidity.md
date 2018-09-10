# Turbidity
Turbidity is a basic measurement of water quality.  It measures the particles that block light, whether organic (algae) or inorganic (sediment).
## Hardware
We are currently using the [[DF Frost turbidity sensor|https://www.dfrobot.com/product-1394.html]].  This gives an analog readout and is designed for use with Arduino, however by connecting it to a [[ADC|https://www.adafruit.com/product/1085]] (Analog to Digital converter) it will convert the voltage output to a long number.

The DF Frost sensor is cheap and easy to get started with, though extracting the output and converting it to [[NTU|https://en.wikipedia.org/wiki/Turbidity]] units may be a challenge.  Long term we may need to look at a better DIY solution (see below), or more commercial solutions.
## Software
Follow the Adafruit instructions for [[ADC|https://www.adafruit.com/product/1085]] software, or use their software as a starting point.
## Resources
* [[DIY Sensor|https://www.instructables.com/id/How-to-Make-Water-Turbidity-Sensor/]]
* [[Good technical read and design|http://www.mdpi.com/1424-8220/14/4/7142/pdf]]
* [[Another solid design|https://people.ece.cornell.edu/land/courses/ece4760/FinalProjects/s2005/jsa25_jyh25/TurbidityMeter.htm]]
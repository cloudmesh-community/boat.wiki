# Sonar
## Types of Sonar
* Simple down signal
* Side scanning
Side scanning sonar project a beam (or multiple beams) sideways from the boat and are designed to show underwater structures: rocks, sunken boats, tree snags, etc.  The processing of this data is complex, often resulting in a 3-D map.  While it is good for creating a three dimensional image, it is less precise for actual distances.
A down-signal sonar projects a single beam straight down and gives a simple depth reading (though may also give information about the hardness of the bottom).  This type of sonar is ideal for bathymetry mapping.

## Sonar and Fish-finders
A lot of people on Lake Monroe have fish-finders that record depth.  [[Lowrance|https://www.lowrance.com/]] and [[Humminbird|https://www.humminbird.com/]] being the two main brands.  These however are not suitable for our needs as the transducers are designed to work with specific displays and often have low level electric pulse signals and proprietary data.  We need something that has an 'open' standard and communicates at a higher level.
Sailboats and yacht have more complex needs; desiring to combine sonar, GPS, radar and engine data into a single console display and auto-pilots.  Equipment for these boats is designed to be integrated into a system composed of parts from potentially different vendors.  As such, it is usually built around NMEA networking standards.
NMEA has two standards, the older 0183 and the newer 2000.  The boating industry is following the car, tractor and other vehicle direction of using a CAN network bus for sensors.  While this standard is better for sensor integration networks, it is a proprietary, binary standard; and actually harder to connect directly into a computer.  The older 0183 standard has an ASCII message and runs on a serial bus - something ideal for hooking into a Raspberry Pi.  Rather than an expensive 'bridge' module, the 0183 only requires a [[simple serial/USB connector|https://www.amazon.com/JBtek-Converter-Adapter-ch340T-Supported/dp/B00NKAJGZM/ref=pd_sim_147_1?_encoding=UTF8&pd_rd_i=B00NKAJGZM&pd_rd_r=e6d9cbda-b495-11e8-97de-971d4c54e3db&pd_rd_w=XNGnx&pd_rd_wg=kIUVf&pf_rd_i=desktop-dp-sims&pf_rd_m=ATVPDKIKX0DER&pf_rd_p=18bb0b78-4200-49b9-ac91-f141d61a1780&pf_rd_r=6Z3T2FEGEWFEEJZRXAEN&pf_rd_s=desktop-dp-sims&pf_rd_t=40701&psc=1&refRID=6Z3T2FEGEWFEEJZRXAEN]]
## Hardware
* [[Airmar DT800 NMEA 0183 Transducer|https://www.imarineusa.com/Airmar44-140-1-02.aspx]]
* [[USB Adapter|https://www.amazon.com/JBtek-Converter-Adapter-ch340T-Supported/dp/B00NKAJGZM/ref=pd_sim_147_1?_encoding=UTF8&pd_rd_i=B00NKAJGZM&pd_rd_r=e6d9cbda-b495-11e8-97de-971d4c54e3db&pd_rd_w=XNGnx&pd_rd_wg=kIUVf&pf_rd_i=desktop-dp-sims&pf_rd_m=ATVPDKIKX0DER&pf_rd_p=18bb0b78-4200-49b9-ac91-f141d61a1780&pf_rd_r=6Z3T2FEGEWFEEJZRXAEN&pf_rd_s=desktop-dp-sims&pf_rd_t=40701&psc=1&refRID=6Z3T2FEGEWFEEJZRXAEN]]
## Software
Sonar software follows the GPS software, the only difference is the serial port identifier and the NMEA sentence being parsed.

## Resources
* [[NMEA|https://en.wikipedia.org/wiki/NMEA_0183]] (National Marine Electronic Association)
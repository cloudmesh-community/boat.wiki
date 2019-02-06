## SiK Radio
General instructions can be found [[here|http://ardupilot.org/rover/docs/common-sik-telemetry-radio.html?highlight=sik]].

It is critical to enable the radio for the vehicle (ie. it has to be done separately for plane or rover.  To do so, edit the appropriate file; see details [[here|https://docs.emlid.com/navio2/common/ardupilot/installation-and-running/#specifying-launching-options]].

For the rover, you would edit the ardurover file as follows:

> sudo nano /etc/default/ardurover

> TELEM1="-A udp:127.0.0.1:14550"  
> #TELEM2="-C /dev/ttyAMA0"
>
> \# Options to pass to ArduPilot  
> ARDUPILOT_OPTS="$TELEM1 $TELEM2"
>
> \# -A is a console switch (usually this is a Wi-Fi link)
>
> \# -C is a telemetry switch  
> \# Usually this is either /dev/ttyAMA0 - UART connector on your Navio  
> \# or /dev/ttyUSB0 if you're using a serial to USB convertor  
>
>\# -B or -E is used to specify non default GPS

Below the line starting with "#TELEM2",  type the following:
> TELEM2="-C /dev/ttyUSB0"

This will enable the SiK radio on a USB port,and you will see the red light blinking when it is communicating to the other radio on the PC.
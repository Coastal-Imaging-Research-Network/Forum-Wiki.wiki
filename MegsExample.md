# Background  
The motivation for designing my coastal video monitoring station was to establish a long-term video monitoring station for studying coastal, estuarine, and riverine processes at the Misa River mouth, in Senigallia, Italy. It was first deployed in July 2015, and we have had near continuous data collection since that time. I have deployed a similar 2-camera system at the Army Corps of Engineers Field in Duck, NC for month long deployments in October 2015 and 2016 to collect stereo video of breaking waves. 

Some of the hardware for the system is similar to Argus stations, but data collection is conducted differently. Unlike Argus, we save all video collected. Videos are post-processed using the Argus Database and CIL toolbox to produce typical Argus products including ortho-rectified snap shots, time exposure, brightest images, darkest images, and cBathy estimates of wave number and water depth.

# Hardware  
The following is a list of equipment for building a station:  
5 outlets: 4 – 16 amp, 1 – 10 amp
Power strip
Power Over Ethernet (POE) switch
* 2 – 8 TB USB3 hard drives
* 4 Point Grey Grasshopper 3 cameras
* 4 Fujinon CXXXXX 12.5 mm lenses
* 4 – 49 mm linear polarizers
* 5 network cables
* 4 GPIO cables
* Computer
 * 2 ethernet cards
 * > 16 GB ram
 * 4 USB ports – at least one USB3
* Monitor cable
* I/O Industries Streams 7 dongle
* Trigger software
* Monitor
* Keyboard
* Mouse
* External trigger adapter
* Trigger power supply

# Software  
* I/O Industires Streams 7 software
* Python script hourly.py to run hourly collections by Streams 7
* JAI GigE camera driver
* Point Grey FlyCapture2 Viewer
* Trigger software, if needed to change frame rate
* WinSCP for file transfer
* Ftptransferagent_stillonly.exe
* Ftptransferagent_stillandvideo.exe and associated .dll libraries

# Computer setup
* Create admin and user account on Windows
* Turn off firewall, or only open one port for the cameras through the firewall 3389 (nothing listening there) -3391
* Set up persistant IP address on Ethernet card to 192.168.0.10, subnet mask 255.255.255.0
 * Click start -> computer -> right click network -> properties
 * Uncheck IP Protocol 6
 * Left click on IP Protocol version 4 -> left click on properties
 * Set permanent IP address
 * Uncheck validate settings
* Check IP configuration
 * Open command prompt (type cmd at search prompt)
 * Type ipconfig /all at command prompt
 * IPv4 Address should be 192.168.10

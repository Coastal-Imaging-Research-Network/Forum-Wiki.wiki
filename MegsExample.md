# Background  
The motivation for designing my 4-camera coastal video monitoring station was to establish a long-term video monitoring station for studying coastal, estuarine, and riverine processes at the Misa River mouth, in Senigallia, Italy. It was first deployed in July 2015, and we have had near continuous data collection since that time. I have deployed a similar 2-camera system at the Army Corps of Engineers Field in Duck, NC for month long deployments in October 2015 and 2016 to collect stereo video of breaking waves. 

Some of the hardware for the system is similar to Argus stations, but data collection is conducted differently. Unlike Argus, we save all video collected. Videos are post-processed using the Argus Database and CIL toolbox to produce typical Argus products including ortho-rectified snap shots, time exposure, brightest images, darkest images, and cBathy estimates of wave number and water depth.

# Hardware  
The following is a list of equipment for building a station:  
* 5 outlets: 4 – 16 amp, 1 – 10 amp
* Power strip
* HP ProCurve2520G-8-POE network switch or other Power Over Ethernet (POE) switch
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
* Configure network switch if necessary
 * Some switches are not configured for jumbo packet size (9000) so make adjustments if necessary
 * Instruction for configuring HP ProCurve2520G-8-POE network switch  (add link)
* Install Point Grey FlyCap2 software
 * Log into Point Grey website
 * Download FlyCapture 2.7.3.18 Viewer
 * Follow Point Grey Grasshopper 3 user’s manual (add link)
 * Cameras LED will blink once for static IP, twice for dynamic IP
 * Set packet size, time stamp, 
 * Save all changes as user defined changes 1 in the camera register, so that the cameras always know your new settings
* Install JAI GigE Camera Driver
 * Download at JAI website
*Download updated wavelet compression filter from I/O Industries [website](www.ioindustries.com/xfer.html)because current wavelet compression does not work for Bayered images
 * Get it from the Streams 7 Compression Filter section of the page
 * Run the .exe in the .zip that you download to install the updated filter
* Make a desktop short cut to Streams 7  
* Set permissions to automatically run Streams 7 as an administrator
 * Right click on shortcut
 * Click advanced
 * Check the run as administrator box
* Make sure appropriate codecs are installed for export (add link to discussion of codecs)
* Configure Windows updates to disable auto install, so it does not restart computer unexpectedly, but still let it auto download updates
* Set Bios to auto start computer
* Set screen saver to auto lock after 10 min
* Set up task scheduler to ping an internet time server before starting to collect data
 * From Start menu choose control panel
 * Right click “System and Security”
 * Right click “Administrative Tools”
 * Double click “Task scheduler”
 * In the right panel under “task scheduler library”, open the dropdown for “Microsoft”, “Windows”, click “time synchronization” to highlight
 * Click “Properties” towards the bottom of the menu on the right panel
 * Choose “Triggers” tab
 * Default is "Weekly - Every Sunday at 1:00 am"
 * Highlight that and click edit
 * Fill in “daily” bubble on top of edit menu in the “settings” section
 * Choose hour from the dropdown menu in the “repeat task every” part of the advanced settings in the dropdown menu
 * Change the start time to 11:59:58, so it updates 2 seconds before data starts being collected
 * Click OK
* Set up auto login and a task to auto start Streams 7 when user logs in
* If using wifi to transfer data, connect computer to wifi using second Ethernet card

# I/O Industries Streams 7 software setup
* Follow Streams 7 User’s manual
 * Set packet size on Ethernet card to jumbo frame size
 * Make sure the jumbo packet size on POE switch, computer, and cameras are all compatible. You may have to adjust these to get data to pass through switch without dropping frames.
 * Plug Streams 7 dongle into USB port
 * Increase the memory in the Streams Administrator program from 750 MB to 3000 MB
 * Install new wavelet compression filter unless it becomes standard in the program
* Make a desktop short cut to Streams 7
* Set permissions to automatically run Streams 7 as an administrator
 * Right click on shortcut
 * Click advanced 
 * Check the run as administrator box
* Set up streams to auto start script
 * In script menu, set startup SDK/python applications
 * Example Python script is: Houlrysnapsandvideo07201509.py

# Camera setup
* Attach lenses and polarizer
* Set aperature on lens to F8
* Connect cameras to POE switch
* Connect POE switch to the computer
* Connect GPIO cables to adapter on external trigger
* Connect trigger to power supply

# Controlling camera
* Open Point Grey GigE Configurator  
 * Set IP addresses on camera and Ethernet card so that they are on the same network
 * If cameras are not on same network as the card, you can’t see the camera
![](https://github.com/Coastal-Imaging-Research-Network/Forum-Wiki/blob/master/images/settingNewCameraConfig.PNG)
_Example screenshot from Point Grey GigE Configurator_  
 * Start Point Grey Flycap2
 * Adjust packet size and packet delay. Typically, use "jumbo" packet size of 9000, but it depends on switch. For example,  
  * Grasshopper 3: 9000 packet size and 35,000 packet delay in Advanced camera settings
  * Some switches don't support the full 9000 packet size, had adjust packet size to 8800
  * For two Fleas running on an inexpensive switch: packet size = 5300, packet delay = 5000, results in bandwidth of 19 MB/s  
 * Set range on shutter and exposure, gain on camera settings. Here are some example settings:
  * Shutter = 40 ms, Exposure = auto, Gain = auto
  * Set everything to auto, but shutter range in advanced camera settings is 1 to 400 ms
*Set output to raw 8, by choosing this setting PG Flycapture documentation says: “Raw is a pixel format where image data is Bayer RAW untouched by any on board processing. Selecting a Raw format bypasses the FPGA/color core which disables image processing, such as gamma/LUT and color encoding, but allows for faster frame rates.”  
* Set custom video mode to Max image size
* Bayer pattern – need to check in registry because it varies with camera model (p75 of Grasshopper 3 user’s manual). To check go to the camera register and type 1040 into register and press “Read Register”
 * Values: 52 = R, 47 = G, 42 = B
 * Grasshopper 3 is RG
 * Flea 3 is GB
* Set Trigger mode to 14 on Trigger/Strobe menu
* Save changes to camera registry user defined 1 in “Advanced Camera Settings”
* Make sure JAI filter driver is checked on start-computer-network, right click properties, change adapter settings, right click local area connection, properties, check JAI filter driver, uncheck point grey filter driver
* Open JAI driver
* Test running all four cameras in JAI driver
* Open Streams 7 as an administrator – see user’s guide for creating a new video library adding new devices

 



# Background  
After hearing a [talk](ftp://cil-ftp.oce.orst.edu/pub/ArgusMeetings/2016-Duck/Day2/1_StanleyArgus12.pptx) by John Stanley at the [2016 Argus workshop](https://github.com/Coastal-Imaging-Research-Network/Forum-Wiki/wiki/2016-Argus-Workshop) on how to make a low-cost, high-quality Argus system, I was inspired to make one myself. Prior to this adventure I had no experience with camera station hardware but had used extensively imagery from an existing camera station dataset. 

# Ingredients  
Cameras: (2) Point Grey Blackfly 5MP GigE (BFLY-PGE-50S5C-C)   
Lenses: Fujinon HF12.5A-1 and Fujinon HF8X-5M  
Controller: Odroid-XU4 running Ubuntu Mate 16.04 (OS on 64GB eMMC chip and data archive on 1TB SSD external drive)   
LAN Hub: Netgear Prosafe GS105 5-port GigE hub  
Power: 12VDC lead-acid battery with 5VDC step-down converter to Odroid (connected to battery tender)  
Network: Verizon 4G MiFi Jetpack 7730L with static IP (unlimited data for $40/month)   
Web Relay thermometer and power state monitor  
Camera housings: APG 24C-AH with 7” and 8.5” barrels  

# Description  
The cameras+lenses are each housed in a weatherproof housing entered by two cables: a GPIO power cable and a cat6 ethernet cable. The guts of the system are housed in a separate weatherproof box which can be mounted several meters from the cameras. The cameras are both controlled by a single Odroid XU4 running Ubuntu Mate linux. John Stanley’s GigE demon “hotm” is used to manage the camera settings, video streams, image capture and processing images into image products and stacks. Dumps, products and stacks are stored on the data archive, while products and stacks are transferred to the office via rsync over ssh.  

The first installation of this build was established on the roof of a hotel in Santa Cruz, CA ([See Santa Cruz Cam (SCC)](https://github.com/Coastal-Imaging-Research-Network/Forum-Wiki/wiki/CIRN-Long-term-sites)). The SCC station is intended as a long-term monitoring site and a test-bed location for implementations of new techniques for remote sensing coastal change by U.S. Geological Survey's Pacific Coastal and Marine Science Center. The region of interest is known for seasonal and interannual morphodynamic behavior including the intermittently open/closed San Lorenzo River mouth and large sediment lobes that move around the headland into Cowells beach. Full frame video data are collected at 2 Hz for 10 minutes every hour during daylight hours for Argus image products, and pixel instruments gather wave run-up, vBar, and cBathy stacks every hour during daylight.

# Further Considerations  
Camera Movement - Video is not transferred to the office, so the pixel instrument coordinates for stack extraction rely on the camera geometry to be known. If camera movement occurs, the geometry must be recalculated at the office and a pixel instrument coordinates list sent to the station computer for stack extraction on the next collection. This is handled semi-automatically on the office computer.  

Heat - the weatherproof housings (camera and guts) have no shelter from the hot California summer sun. I've noticed the Odroid has turned itself off a few times after the internal temperature exceeds ~180F. Not yet sure how to increase cooling while keeping out the humid, salty sea air. 

Memory Buffer - We had initially though that a single Odroid XU4 would only be able to control a single camera, but were actually able to get it to run two cameras. Depending on the collection frame rate and power load, it might be better to use an additional Odroid (they're ~$65 each). 







# Background

This coastal video monitoring station was installed by the U.S. Geological Survey (USGS) to collect observations that will improve our understanding of coastal change. These observations will be used to evaluate and develop computer models for predicting coastal water levels driven by surge and waves, which are used by the USGS to identify the vulnerability of our coasts to flooding and erosion during storm events.

The camera station began operating continuously in January 2017. Videos are collected for 17-minutes at the beginning of every daylight hour and are processed on site to produce standard Argus products (snapshot, time-exposure, time-variance, brightest and darkest images, and runup timestacks). These image products are then sent to our server to be post-processed to create ortho-rectified image products and to extract runup timeseries. After processing, the original videos are not saved due to data storage and transfer limits between the local camera computer and the server.

# Hardware

The video camera is mounted on the roof of a local 6-story hotel, and the computer is located in a temperature-controlled elevator-control room on the ground floor of the hotel. On the roof, there is an electrical outlet to power the camera and an ethernet port that connects to the elevator room, and in the elevator-control room there is a LAN connection.

* **Video Camera:** Prosilica GT 3400C GigE camera by Allied Vision Technologies  
* **Camera Lens:** Fujinon 12.5mm  
* **Computer:** Cappuccino Echo77FW PC running Windows 7
* **Camera Mount:** ballast weighted, non-penetrating mount with vertical mast, connected to horizontal arm supporting the camera within a Pelco weather-proof housing

![Camera mounted on the roof of a hotel in Madeira Beach, FL.](https://github.com/Coastal-Imaging-Research-Network/Forum-Wiki/blob/master/images/madbeach_cameraMount.jpg)


# Software

### Camera Control: 
* GoToMyPC (for remote control)

### Image Collection:
* Streams7 by IO Industries  
* Python script  

### Image Processing: 
* batch script 
* Matlab executable 
* Windows Task Manager (for automation) 

### Data Transfer: 
* batch script 
* Windows Task Manager (for automation) 

### Image Post-Processing: 
* Matlab executable 
* Windows Task Manager (for automation) 

# Workflow

### Computer Set-up

* log-in as Administrator 
* set-up GoToMyPC 
* set computer to NOT sleep 
* disable Auto Install so computer does not automatically restart 
* set computer to auto-restart after system failure/power outage 
* set computer time to GMT 
* set-up time synchronization with internet time server (run Tardis with Windows Task Manager)

### Video Camera Set-up

### Image Collection

### Image Processing

### Data Transfer

### Post-Processing

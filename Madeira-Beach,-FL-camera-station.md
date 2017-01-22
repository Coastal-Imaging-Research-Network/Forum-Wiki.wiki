# Background

This coastal video monitoring station was installed by the U.S. Geological Survey (USGS) to collect observations that will improve our understanding of coastal change. These observations will be used to evaluate and develop computer models for predicting coastal water levels driven by surge and waves, which are used by the USGS to identify the vulnerability of our coasts to flooding and erosion during storm events.

The camera station began operating continuously in January 2017. Videos are collected for 17-minutes at the beginning of every daylight hour and processed on site to produce standard Argus products (snapshot, time-exposure, time-variance, brightest and darkest images, and runup timestacks). These image products are then sent to our server to be post-processed to create ortho-rectified image products and to extract runup timeseries. After processing, the original videos are not saved due to data storage and transfer limits between the local camera computer and the server.

# Hardware

The video camera is mounted on the roof of a local 6-story hotel, where there is a power outlet and ethernet access. The camera is located in a temperature-controlled elevator room on the ground floor of the hotel, where it is connected to the roof-ethernet.

* Video Camera: Prosilica GT 3400C by Allied Vision Technologies  
* Camera Lens: Fujinon 12.5mm  
* Computer: Cappuccino Echo77FW PC  

# Software

* Camera Control: Streams7 by IO Industries and Python script
* Image Processing: batch script to run a Matlab executable, automated using Windows Task Manager
* Data Transfer: batch script, automated using Windows Task Manager
* Image Post-Processing: Matlab executable, automated using Windows Task Manager

# Workflow


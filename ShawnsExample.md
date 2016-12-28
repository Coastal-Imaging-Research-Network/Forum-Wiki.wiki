
## _Shawn's 1st time_  
A step-by-step account of building a GigE camera observatory, without prior knowledge of the hardware side of camera systems. 

### Background
After using imagery from an established 2-camera observation system, I decided that I wanted to learn how to build my own camera system. I was further inspired by a [talk](ftp://cil-ftp.oce.orst.edu/pub/ArgusMeetings/2016-Duck/Day2/1_StanleyArgus12.pptx) given by John Stanley at the [2016 Argus workshop](https://github.com/Coastal-Imaging-Research-Network/Forum-Wiki/wiki/2016-Argus-Workshop) on how to make a low-cost, high-quality Argus system for <$2500/camera. This page serves to document my adventure, so that anyone can repeat the build. Please keep in mind that I am new to the world of camera hardware and never attempted to build a camera system before. As such, there are certainly many more graceful solutions possible and comments/suggestions are welcome. 

### Initial Constraints
In the beginning of this project, my desire to build a camera trumped my actual budget for one, which was non-existent. So, low-cost was a must. Whenever possible I chose to use parts that we had on-hand. Also, I worked under the notion that if I could just get a single camera to behave, then I could gain support by the financial powers-that-be to complete the final product, which I foresee would be a 2-3 camera system. 

The location that I eventually want to install the system is a permanent steel-beam communications tower nearly 200' above ground level. The tower has other equipment installed which is powered and controlled via a server room at the tower's base. Internet connectivity is also available at the tower. The availability of power and internet reduce the constraints on the observatory build. In situations without access to power and cabled internet, this build could be modified to run from 12V DC power and a "MyFi" (4G) cellular data plan. Space in a server room also enables the build to run from a dedicated desktop/laptop computer, rather than trying to minimize the sapce requirements of the computer using something like a [Odriod XU4](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G143452239825). 
I must admit that the idea of creating a self-supported tiny observatory is very attractive, but as this is my first time I chose to walk with _baby steps_. 

### Plan
<insert schematic diagram here>

### Hardware
Given that the camera(s) would eventually be mounted atop a 200'+ tower and controlled by a computer at the base of the tower, I chose a Gigabit-Ethernet ('GigE') camera. In contrast to USB3, in which signals deteriorate over distances beyond 5m, GigE is rated to transmit data over distances up to 100m through Cat5 or Cat6 ethernet cable. 

John Stanley spoke highly of Point Grey cameras in general, and suggested that the Blackfly might be a good choice. I went with the 5MP color CCD version ([BFLY-PGE-50H5C-C ](https://www.ptgrey.com/blackfly-50-mp-color-gige-poe-sharp-rj32s4aa0dt)), but there are many other options available to suit your needs. 

My eventual target was located between 1km and 3 km from the camera. To balance the demand for fine resolution and field of view, I decided to go with a 12.5 mm lens and hope to expand the field of view by using multiple cameras (ideally 3) with slightly-overlapping fields of view. After a lifetime of experience with building camera systems, John Stanley offered the advice: "Unless the lens says 'Fujinon', it's probably a problem lens." So I went with a Fujinon lense that fit my camera. 

< THIS PAGE IS UNDER CONSTRUCTION!! Please come back soon... >  
 

















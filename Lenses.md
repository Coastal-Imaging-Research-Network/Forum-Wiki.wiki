# Brands
Lens choice depends on camera. Check with camera manufacturer for the best lenses for your cameras.  
Here are links to some frequently used lenses:  
[Fujinon c-mount high definition](http://www.fujifilmusa.com/products/optical_devices/security/high-def/)  
[Fujinon fixed focal length](http://www.fujifilmusa.com/products/optical_devices/security/fixed-focal/index.html)  

# Vignetting
Vignetting occurs when the lens size is smaller than the chip on the camera. See the example of vignetting below.  
![](https://github.com/Coastal-Imaging-Research-Network/Forum-Wiki/blob/master/images/fullResVignetting.png)

# Lens Distortion
The photogrammetric relationships used to convert between image and world coordinates or into other image configurations like rectifications are based on the perfect pin-hole camera model.  However, all camera-lens combinations have some amount of lens distortion that must be compensated for.  This is done through lens calibration.  Figure 1 shows an example of an image with extreme barrel distortion collected using a DJI Phantom 2 (Vision Plus), typical also of many GoPro images.

![](https://github.com/Coastal-Imaging-Research-Network/Forum-Wiki/blob/master/images/DJI00343.png)

_Figure 1.  Example snap from a Phantom 2 with a great deal of barrel distortion.  Note how curved the horizon is.  Distortion scales with distance from the image center so the pier looks straighter than the horizon because it is mostly closer to the image center._

An advanced and free software package for dealing with lens distortion has been created by Jean-Yves Bouguet of Caltech and can be found by googling ‘Caltech lens distortion’ or using the link 
https://www.vision.caltech.edu/bouguetj/calib_doc/index.html.

The package has extensive documentation.  However we will repeat the basis of the algorithm here.  

The Caltech toolbox performs the calibration of a camera/lens system based on viewing a checkerboard target from a suite of viewing angles (for example, Figure 2).  Corners across the entire target are automatically detected based on user-clicked locations of four outside corners, always in the same order from the top-left determined in the first image.  Chose these enclosing corners such that full squares lie on the outside, not just small fractional parts of squares.

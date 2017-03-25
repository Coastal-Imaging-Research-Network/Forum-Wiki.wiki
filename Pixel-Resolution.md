[[ ← Previous topic: Sampling Goals | Sampling Goals ]] |  [[Next topic: Mounting Platforms → | Mounting Platforms ]]  

## Pixel Resolution  
 The discussion herein is extracted from the more complete summary of Argus written by [Holman and Stanley (2007)](http://dx.doi.org/10.1016/j.coastaleng.2007.01.003).

The imaging geometry for cameras is usually modeled by light rays passing through a pinhole (the ideal lens) onto the sensor chip located behind the pinhole at a distance given by the focal length, f, thus forming an inverted image.  The equivalent geometry is found by placing the film plane at a distance f in front of the pinhole to form a positive image.  The pixel resolution is then the ground footprint if light shone from the pinhole through any pixel onto the imaged surface.  It can be thought of as having components in both the range (the direction radially away from the camera) and cross-range (azimuthal) directions.

In the cross-range direction the resolution is given by the small angle subtended by a pixel times the range, R.  For a lens with NU pixels in the horizontal direction and a focal length of f, measured in pixels (see lens calibration discussion), one pixel subtends and angle of NU/(2f) radians, so the cross-range resolution will be  

    Delta-cr = R*NU/(2f)             (1)

The vertical size of a pixel is roughly the same as the horizontal.  However, when viewing a horizontal surface at an angle this distance will stretch out toward the horizon like long shadows near sunset.  The stretch depends on the angle, represented by the horizontal range (roughly the same as the slant range, R) divided by the camera height, zc, given a range resolution of 

    Delta-r = R^2/zc * R*NU/(2f)     (2)

For real applications we need to project these values onto cross-shore and longshore components of the local coordinate system.  This is done by multiplying by the cosine and sine of the camera azimuth angle, relative to the x-axis (usually positive offshore).  Note that the limiting resolution will be due to the worse of the projected range or cross-range component.  For example for high tilt angles (close to the horizon), pixel footprints become very long and skinny (like your sunset shadow) so the range resolution dominates both the longshore and cross-shore components for most viewing directions.
Figure 1 shows an example pixel resolution map.

![](https://github.com/Coastal-Imaging-Research-Network/Forum-Wiki/blob/master/images/resmapExample.png) 	

_Fig. 1. Cross-shore (upper) and along-shore (lower) pixel resolution maps for the “Jan van Speyk” Argus Station at Egmond, The Netherlands (from Aarninkhof, 2003). The changing resolutions of each of the five cameras at this site are apparent and result from the different lenses._  

Resolution maps can be created using the routine resMapLocal.m in the Support-Routines repository.  The algorithm returns resolutions in two ways, in the range and cross-range directions, and in the alongshore and cross-shore directions.  

Holman, R. A. and J. Stanley (2007). "The history and technical capabilities of Argus." Coastal Engineering 54: 477-491.

[[ ← Previous topic: Sampling Goals | Sampling Goals ]] |  [[Next topic: Mounting Platforms → | Mounting Platforms ]]  

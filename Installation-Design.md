[[ ← Previous topic: FOV and Lenses | FOV and Lenses ]] |  [[Next topic: Example Design → | Example Design ]]  

##Installation Design
The primary goal of an installation design is to select appropriate cameras and lenses to yield adequate pixel resolution over a design world space.  Usually the target sampling space has cross-shore and longshore extents and there may be a worst-case required pixel resolution.  Since camera resolution degrades with range, designing for a minimum resolution at the furthest range implies that near ranges will be highly over-sampled.  Pixel tools are based on the assumption that most analyses do not require retention of all of the sampled pixels, so only data from the required pixels are retained.  Pixels tools are described [elsewhere].

The steps in an installation design are 1) define a local coordinate system and the region to be sampled in local coordinates, 2) determine the camera location in that coordinate system, 3) choose a specific type of camera, and 4) choose specific lenses.  The process is often iterative, as different options are explored.  

###1.  Local Coordinate System
This is really a personal choice.  For Argus installations, we have always defined a local coordinate system in meters with the positive x axis pointing offshore, positive z oriented up, and positive y to the left as you look out to sea (forming a right-hand coordinate system).  We usually choose the origin to be some convenient local location, a benchmark, or even the location of one of the cameras.  Once chosen, all analyses will be expressed in these units.  It is useful to have a routine to convert from local to geographic coordinates.  In the CIL we have our own routines called Argus2LatLong etc.  It can be useful to define your vertical datum to be compatible with tidal data to allow simpler rectification and tidal corrections.

Some people choose to use geographic coordinates directly, usually local UTM coordinates.  However, numbers are usually of order 10^6 so not convenient for labeling axes or for anything really.  Also, some nonlinear search routines in Argus analyses will lose accuracy if large x-y coordinates are used.  You should use lat-long values since these are not a rectilinear system.  

Having defined the coordinate system, you can then define the sampling region of interest.  On a straight beach this would usually be roughly symmetric in the longshore direction about the camera location and would extend from a shoreward limit (perhaps the dunes) to some offshore limit well outside the surf zone.  

As an example, the coordinate system at the Field Research Facility at Duck, NC, was defined when the site was established and has the x origin well behind the dune and the y origin at the south property line such that all areas of interest had positive x and y coordinates.  The pier at the center of the property is roughly at y = 500 m and a sensible area of interest is y values between 0 and 1000 m and x values from 50 (roughly the dune crest) to 500 m.  With improved cameras, we have recently designed a span of 750 m on either side of the pier and an offshore limit of 800 m.  

###2.  Camera Selection.  

As I attempt to build my own 'home-made' Argus system, I often seek advice from John Stanley (who has a wealth of information from decades of experience). I aim to incorporate those tips into the wiki somewhere. However, until those tips find their way into the appropriate location, they will temporarily reside in this notepad. 

Camera Settings:
It ~~is important~~ _will make your life easier_ to ensure that the extrinsic parameters (e.g. camera geometry) remain constant throughout image capture activities. Obviously the camera position changes constantly when observing from a UAV platform, but post-processing requires greater effort to resolve the camera position. To help minimize changes to extrinsic parameters, use a fixed-focal length lens with fixed [aperture](https://en.wikipedia.org/wiki/Aperture). A constant aperture is achieved by fixing the iris (the diaphragm within the lens) to a particular f-stop aperture constrains the amount of light available to the camera sensor and will impact the images captured. John suggests fixing the iris at f8. (  
I usually fix the iris at f8. The exposure (shutter) and gain are set by
the software I use automatically. As things get darker I lengthen the
exposure until it hits the limit I set (usually 0.1s) and then increase
gain (which increases noise).

> 2) Capture: What do you use to schedule image capture events? E.g. if
> I want to collect 20min of video at 2fps every half hour? (BTW, at the
> moment I'm using Win7 rather than linux). I assume that I can just use
> the windows task scheduler with a batch script that controls FlyCap
> recordings via command line, but have not had a close look yet.

I don't know if FlyCap can do that. Never tried. You'll wind up with a
long postprocessing step after you get a recording to get to the
standard Argus products, and if you've compressed the recording (H.264
or whatever) you'll lose resolution.

> 3) Mounting: This camera is so tiny and the lens is much heavier. I
> feel like it would be better to mount the lens to something using one
> of those collar mounts rather than the little tripod adapter mount on
> the bottom of the camera housing.

I've had no problem using the camera mounting adapter even with larger
lenses.

> Eventually I imagine stuffing the unit in a Pelco EH2508 housing (or
> similar). In your experience are those cyclindrical housings ok or do
> you prefer the rectangular ones?

I currently use the cylindrical ones. There is no significant difference
in the shape, but there is a problem you'll see in the long run with a
flip-top housing. The body of the housing is aluminum, the latch is
stainless steel, and the pop rivets holding the latch to the housing are
regular steel The rivets will corrode. You'll come back to your station
and see that the top has flipped up with the latch hanging off the back
end of the top. A cable tie solves this, but is not elegant.

>  Do they have a 1.4"-20 nut inside like a typical tripod, or how is
> the camera/lens mounted inside?

They have a long slot or multiple holes that a 1/4" machine screw will
fit through.
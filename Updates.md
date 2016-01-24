2016-01-24 They talk
--------------------

Quick update! They talk! I put together a small Arduino program and coded a little C++ library to manage the serial connection to the Arduino controller, and they seem to talk quite nicely.
Nothing fancy, after all it's just writing on the right file, so no rocket science here.
Anyway through the Arduino and an Adafruit motor shield I can actually control the speed of the motor from my C++ program.
So the news is that the minimum requirements for the project to work, at least software side, it's there.
Now I can start doing some real test, using the real mount and start trying to track some stars.
I decided that for this phase, where i need to come up with a decent algorithm to modulate the motor speed, I'm going to use the main telescope as guide scope. 
In this way I don't need to modify the mount to host the guide telescope for the time being, instead the telescope will correct itself in a pretty useless manner. Actually not entirely useless, since it may come useful to have the main scope auto-correcting itself when photographing the moon and planets.
For this reason I decided to add an option which permits to store all the frames captured while tracking.

2016-01-18 Master merged
------------------------

Yay! Merged! I thought I almost done for now with the Computer-vision part of the system, at least for what I can do for now, and so I decided to merge it into the master branch.
In the last couple of days I cleaned up the code a little bit, and used the videos recorded last time to come up with a seemly working calibration feature for the system.

It effectively detects the direction of movement of the image and rotates the subsequent frames accordingly, in order to have the declination movement aligned with the x axis of the image.

I added even a simple mechanism to start/stop the tracking, the idea is to let the motor spin at its default speed when not tracking.

I'm not completely satisfied with my code at the moment, it's quite cluttered in the main loop which captures the images from the source, but I think I'll clean it up later on, since I expect a major rewrite, when I'll start testing it for real :)

Now the path leads to tackling the communication with Arduino and the motor. So I'm going to come up with some ideas on how to manage the throttling of the motor.
I think it's not enough to keep the relative speed of the tracked object to zero, because it will eventually accumulate errors without trying to recover from them.

In the sense that if the friction slips for a little while the system will try to torture a little bit the motor to recover the lost speed, and then ease when the speeds match. But the error will not be recovered.

I need to come up with a way to keep the distance between the starting position of the object and its current location as close as possible to 0, trying to avoid to end up in an endless "spring effect". But only direct experience will tell.


2016-01-14 Star testing
-----------------------

I'm back, tonight I did some video captures through my designed guide scope, mainly in order to test the webcam in real conditions. I've mixed feelings about it.

A little problem I encountered it was that the adapter for the focuser is quite long and keeps the sensor too far away from focal point of the telescope, so the webcam never going to focus properly.
Luckily enough, unscrewing the adapter from the webcam body turns out to be a pretty solid solution. The camera body is a bit slimmer than the focuser, but the locking screws can still keep everything in place quite firmly.

Due to the fact that I was pointing the scope through the window I had a very narrow portion of the sky available to look for targets. 
I tried with some stars around the Orion Nebula, but they didn't show up in the camera field. So I tried with Rigel, everything went fine and I managed to capture some minutes of footage.

But Rigel is a very bright star (Mag. 0.13), I need to do some other test and see what is the limit for the camera. I hope it can pick up signal from stars with magnitude around 2, so I'll have plenty of targets in every region of the sky.

The footage collected today will come useful for a feature I think I'm going to add to the system, which is a calibration phase to be run before starting the real tracking. I want to track a star for 10/20s with the motor turned off. This will provide the system with enough data to deduce the direction of the star movement across the camera sensor due to Earth rotation.

With this information should be easier tell apart declination shift due to poor polar alignment from R.A. error caused by the motor spinning at the wrong speed.

2016-01-10 Updates
------------------

Wow it seems to work! Running the system on my test video, which by the way is a clip of Saturn I recorded some years ago, it correctly tracks the movements of the object around the frame.
And the processing time is around 0.006 s. I call it a win for now.

I'm relying on the implementation of phase correlation (https://en.wikipedia.org/wiki/Phase_correlation) offered by OpenCv, and it seems to work just fine.

I go through a bit of preprocessing of the image to get better accuracy. Nothing fancy, just convert the image in B/W (binary) to get rid of noise in the dark areas of the frame (which I expect to cover around 90% of the image. Hey, it's night after all). At the moment I put there a nice and round constant to act as a threshold for the conversion, later on maybe I'll come up with something smarter.

I was thinking to add a Gaussian filter before the B/W conversion, to smooth things out since I was fearing that due to the hard threshold some shapes in the image could change sensibly between two frames. But turns out that this is not the case. Saturn in the clip is a quite large and dim object, but once the threshold is set on a reasonable value OpenCV deals with it just fine.

So I decided I'm going to spare the time of the Gaussian filter to have more time available between incoming frames to communicate with the Arduino. Anyway, keeping what I said earlier as valid, I don't think to be near a critical limit as for framerate. Fingers crossed.

I created a different branch (_dev_) where I'll be going on developing and testing out ideas, features will be merged into _master_ as soon as they begin to work somewhat consistently.

Ok, now I'll be off for some days due to some real-life matters I need to attend, so all will be quiet in the near future. Bye.


2016-01-10 Project structure and test mode
------------------------------------------

I started today throwing together some code. Since here it has been rainy and cloudy in the last couple of days I started out by implementing a 'test mode' where I can feed the system a video file and test out the shift evaluation.

My objective in the short term is to implement the core algorithm which will evaluate the amount of shift between two images, and check how much time my laptop takes to run it. So I'll have an idea of the framerate it can achieve.

Thinking about framerate, I suspect it won't be really crucial to have it very high. Considering that the webcam spews out images at 15 fps minimum, I fear that the amount of shift between two consequent images will be under the pixel, so it will go unnoticed. Anyway I think that knowing where is the ceiling of the system in term of performance it's a good thing. You know, maybe someone out there is planning to use my system with a 25 MP camera as tracking device.

Meanwhile I'm removing a bit of rust from my C++ skills, and playing a bit with CMake. Nice tool indeed.


2016-01-09 First bumps
----------------------

Ok, so problems right from the beginning, I spent a day and a half trying to get images from my Venus webcam.
No way, I decided it's brain dead. So I'm switching to my old Philips Toucam 740 as camera of choice from now on.
This means that I'm losing some definition (max 640x480) but the sensor is a CCD and should deliver some higher quality images.

If you are curious here you find some details of the story so far.

The webcam is detected and the kernel loads the correct module (uvcvideo), but softwares like cheese or guvcview can't grab images from the device. All I get is different flavors of a timeout error on the USB connection.

I think I got misguided by a couple of posts on the Internet which complained about symptoms like mine. They stated that in kernel 3.16 a bug was corrected in uvcvideo, and all the userspace application using the driver are now broken, since they relied on the very bug to work. WTF. Really I don't buy it.

To get around this situation, yesterday night I tried to access the webcam more "directly" using libuvc, and trying to debug the damn thing, but while the image format negotiation and camera settings transmission seem to work correctly, I still receive only a stream of empty packets from the device.

Only this morning I tried it in Windows, with its own drivers and software... aaaand a nice black frame it's all this cam can give. Which I find consistent with my empty stream coming from libuvc. Which in turn is consistent with a brain dead diagnosis.

So I need to change my reference camera, I have a Philips Toucam 740 lying around, which I <s>have been robbed for</s> _bought_ on ebay with the purpose of using it for astrophotography.

But the Venus cam was handy because it came with a telescope-friendly body, with a couple of adapters for focusers of different sizes. So I decided to transplant the PCB of the Toucam in the body if the Venus, and unbelievably it just fits. Really it fits!

The sensor is (almost) perfectly aligned with the hole in the case and the PCB is big enough to touch the case borders and stay in place. I truly couldn't believe it!

So I went for my usual cardboard+tape thing to keep it all together and now it seems robust enough to withstand some work. 

The cam is very old, so it's not supported by v4l2, and therefore openCV can't access it, out of the box. But preloading v4l2convert.so did the trick and now I can see a beautiful stream of images coming from the dear old Toucam.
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
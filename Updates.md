2016-01-09 First bumps
----------------------

Ok, so problems right from the beginning, I spent a day and a half trying to get images from my Venus webcam.
No way, I decided it's brain dead. So I'm switching to my old Philips Toucam 740 as camera of choice from now on.
This means that I'm losing some definition (max 640x480) but the sensor is a CCD and should deliver some higher quality images.

If you are curious here you find some details of the story so far.

The webcam is detected and the kernel loads the correct module (uvcvideo), but softwares like cheese or guvcvideo can't grab images from the devices. All I get is different flavors of a timeout error on the USB connection.

I think I got misguided by a couple of posts on the Internet which complained about symptoms like mine. They stated that in kernel 3.16 a bug was corrected in uvcvideo, and all the userspace application using the driver are now broken, since they relied on the very bug to work. WTF. Really I don't buy it.

To get around this situation, yesterday night I tried to access the webcam more "directly" using libuvc, and trying to debug the damn thing, but while the image format negotiation and camera settings transmission seem to work correctly, I still receive only a stream of empty packets from the device.

Only this morning I tried it in Windows, with its own drivers and software... aaaand a nice black frame it's all this cam can give. Which I find consistent with my empty stream coming from libuvc. Which in turn is consistent with a brain dead diagnosis.

So I need to change my reference camera, I have a Philips Toucam 740 lying around, which I <s>have been robbed for</s> _bought_ on ebay with the purpose of using it for astrophotography.

But the Venus cam was handy because it came with a telescope-friendly body, with a couple of adapters for focusers of different sizes. So I decided to transplant the PCB of the Toucam in the body if the Venus, and unbelievably it just fits. Really it fits!

The sensor is (almost) perfectly aligned with the hole in the case and the PCB is big enough to touch the case borders and stay in place. I truly couldn't believe it!

So I went for my usual cardboard+tape thing to keep it all together and now it seems robust enough to withstand some work. 

The cam is very old, so it's not supported by v4l2, and therefore openCV can't access it, out of the box. But preloading v4l2convert.so did the trick and now I can see a beautiful stream of images coming from the dear old Toucam.
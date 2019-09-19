# Fixed Foveated Rendering
## What is it, why do I need it
In short: The human eye can only see sharp in a very small area (the fovea). That's why we move our eyes constantly to get the feeling that our whole view is a sharp image.
The idea of foveated rendering is, to only render the small portion of the screen where we look at at the highest resolution, and the other parts at a lower resolution. This would massively increase the performance without any noticeable visual impact.
But it has one drawback: You need to track the movement of the eyes. While there are already headsets out there that have eyetracking, the quest does not have it. 

That's why oculus is using Fixed Foveated rendering. There is some research that shows, that if you assume that the user looks at the center of the screen, some parts of the image are more important than others ([Oculus](https://developer.oculus.com/documentation/mobilesdk/latest/concepts/mobile-ffr/)). Many games on the Quest use this to improve rendering performance.

## FFR in ALVR
That's not how ALVR is using it :P 

We don't have any influence on how games get rendered, we only get the final rendered image that should be displayed.

What ALVR normally does is: 
- takes that image
- encodes it as a video with the resolution you set at the video tab 
- transmits it to the Quest
- displays the video

With FFR:
- takes the image
- projects the image, keeping the center area at the resolution you set at the video tab, reducing the resolution at the outer regions
- encodes it as a video with the new, lower overall resolution
- transmits the video to the Quest
- reprojects the video to the original size
- displays the image

**Advantages**: Lower resolution results in faster encoding and decoding of the video which will decrease overall latency.  Same bitrate at lower resolution results in higher image quality. On slow networks, bitrate can be reduced resulting in the same quality as without ffr.

**Drawbacks**: Using the project, reproject results in a slightly blurry image. Increasing the foveation strength will result in visual artifacts

## Configuration
That depends on your perception. You should try different settings going from foveationStrengthMean= 2 up to 5. You can use any fraction you like (2.25...)
The higher you go, the more visual artifacts you will see at the edges of the screen.

FFR adds a little blur to the image you can compensate by setting the initial video resolution to 125%. This, hopefully, wont be necessary in the future.



 


[wikipedia](https://en.wikipedia.org/wiki/Foveated_rendering)
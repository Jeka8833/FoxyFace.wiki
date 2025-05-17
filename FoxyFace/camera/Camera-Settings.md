# Introduction

## How do I open the camera settings?

1. Start the FoxyFace program if it is not running.
2. Click on the "Settings" button as shown in the figure:<br />[[/images/FoxyFace/camera/settings/OpenCameraSettings.png]]<br /><br />
3. You will see the Camera Settings window open.

## Open Camera Preview when you set up the camera

This will help you see right away if you have misconfigured something.

1. Start the FoxyFace program if it is not running.
2. Click on the "Preview" button as shown in the figure:<br />[[/images/FoxyFace/camera/settings/OpenCameraPreview.png]]<br /><br />
3. You will see the Camera Preview window open.

<br/>

# Camera settings and description of the parameters

> [!important]
> Don't forget to click on the “Apply and Save” button after you have changed the settings!

## Camera ID

This is the camera number in the system, the first camera always starts at 0, and then in ascending order. If you see "No Image" in the Camera Preview window, it means that the camera is either not enabled or you have selected the wrong Camera ID. If you have many cameras, try adding 1 to each Camera ID and pressing the “Apply and Save” button to find the right camera.

## Width and Height

This is the output size of the image from the camera. Try to observe the aspect ratio of the camera image. Incorrect aspect ratio will result in your face not being recognized or being recognized with large distortions of the mask.

## Vertical Flip, Horizontal Flip and Rotate 90 Degree

These options rotate and mirror your image. Needed when face tracking is mirrored or rotated. 

<br/>

# Improving the quality of facial tracking 

## Basic Recommendations

1. Illuminate the face evenly and do not use face tracking when there is a lack of light.
> 	It's not a strict rule, but you'll definitely see a difference in tracking.
2. Try to find a place for the camera to always see your whole face.
>	Ideally, the camera should be in the center of the cursor from VRChat, but this is difficult to implement in most cases. But this **does not** mean that you need to block the visibility of the monitor with your camera! If the camera can't be moved, don't move it (you probably won't lose face tracking quality).
3. If you are far away from the camera and your face takes up less than 256 pixels, think about increasing the values for Width and Height.

<br/>

## Setting Width and Height

> [!tip]
> If you see a 640x480 value on a site or a preview, it means that Width is set to 640 and Height is set to 480.

You need to find a balance between camera FPS, MediaPipe FPS, and image size from the camera.

If you don't know what resolution your camera is capable of, try to find out with the help of [this](https://webcamtests.com/resolution) site.
But not always the maximum resolution of the camera is good, some cameras reduce FPS when you increase the resolution, and also it will dramatically increase the load on your computer, as neural networks will have to process more pixels.

> [!tip]
> I read the paragraph and didn't understand how to do it, then **you'd better skip this paragraph** or find the best value of width and height by experimentation.

<br/>

### Incorrect image aspect ratio (Width and Height) is harmful

If the MediaPipe Preview window shows "No Image" or you see that the mask is not properly applied to your face (Example image below), then you have not kept the aspect ratio of the image from the camera.<br />[[/images/FoxyFace/camera/settings/IncorrectMask.png]]<br /><br />
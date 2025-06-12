# Introduction

## How do I open the Manual Calibration window?

1. Start the FoxyFace program if it is not running.
2. Click on the "Settings" button as shown in the figure:<br />[[/images/FoxyFace/calibration/manual/OpenProcessingSettings.png]]<br /><br />
3. You will see the Manual Calibration window open.

<br/>

# Description of tabs
## Head Global

This tab contains the head position and rotation settings. 

> [!warning]
> Almost no avatar currently supports these parameters, so you will have to modify your avatar or use [Selfie Expression](https://wiki.vrchat.com/wiki/Selfie_Expression).
> - Avatar modification path - to make the avatar move you need to set [DeskyMode](https://github.com/kusomaigo/DeskyMode/tree/main) in the avatar and compile VRCFT from the [master branch](https://github.com/benaclejames/VRCFaceTracking). This is all very complicated for beginners.
> - Selfie Expression path - you need a paid [VRC+](https://wiki.vrchat.com/wiki/VRC%2B) to activate Selfie Expresion. And then connect VRChat and FoxyFace to the webcam from OBS (To avoid the limit of connected applications to one camera and to split the video stream). The author has not tested this method as he does not have a VRC+.

### Center Head Rotation -> Reset Button

Resets the head rotation calibration you may have performed with Auto Calibration.

## Head Upper

This tab contains eyebrow and eye settings.

## Head Bottom

This tab contains settings for the tongue, cheeks, nose and mouth.

<br/>

# Example description for one of the parameters

[[/images/FoxyFace/calibration/manual/ManualCalibrationEntryExaple.png]]<br /><br />
Here is an example of a description of one of the parameters (The numbering in the list below matches the numbering in the photo above):
1. Parameter Name & Value:
> Shows the name of the parameter and its current value. Most of the descriptions of parameter names can be found [here](https://arkit-face-blendshapes.com/).
2. Parameter Source
> There are several sources:
> - Disabled - Indicates that the parameter is disabled and will not be passed to VRChat.
> - MediaPipe - Indicates that the parameter value will be taken from the output of the MediaPipe neural networks.
> - Babble - Indicates that the parameter value will be taken from the output of the Babble neural network.
3. Max Negative
4. Neutral
5. Max Positive
6. Output Value (number form) & Warning message
> 
7. Output Value (percentage bar form)



> [!NOTE]
> A lot of information is missing, will be added later.
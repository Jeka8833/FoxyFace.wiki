Do it in this order and you should be able to find and edit the configuration:
1. Click the "Output" tab.<br />[[/images/FoxyFaceVRCFTInterface/OpenOutputTab.png]]<br /><br />
2. Look in the console to see where the configuration file is located. The message may change, but I think you'll find it.<br />[[/images/FoxyFaceVRCFTInterface/config/edit/GetConfigPath.png]]<br /><br />
3. Navigate to the folder where VRCFT stores the data.
	 - If you see the path "*\[Something\]\AppData\Roaming\VRCFaceTracking\\\[Something\]*" in step 2, then use [this instruction](Open-VRCFT-Data-folder).
	 - If you see the path "*\[Something\]\AppData\Local\Packages\\\[Something\]*" in step 2, then use [this instruction](Open-VRCFT-Packages-Data-folder).
 4. Navigate to the `Configs` folder.<br />[[/images/FoxyFaceVRCFTInterface/config/edit/OpenConfigsFolder.png]]<br /><br />
 5. Navigate to the `FoxyFace` folder. [[/images/FoxyFaceVRCFTInterface/config/edit/OpenFoxyFaceFolder.png]]<br /><br />
 6. Open the `FoxyFace.json` file with any text editor (Programs that can open this file: [Windows Notepad](https://en.wikipedia.org/wiki/Windows_Notepad), [Notepad++](https://notepad-plus-plus.org/), [Sublime Text](https://www.sublimetext.com/) and so on).<br />[[/images/FoxyFaceVRCFTInterface/config/edit/ConfigExample.png]]<br /><br />
 7. Restart VRCFT.
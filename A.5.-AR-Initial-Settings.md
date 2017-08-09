## AR Initial Settings ##

Based on how your app works, you may need the AR experience to initiate in different modes. For example, you may need to use the front camera at the beginning of your experience. Or maybe you need to set the camera resolution at a specific value or many other configurations. The best place to do that is before running the AR experience. 

**NOTICE: This documentations is NOT complete. More updates, soon...**

```actionscript
var _arSettings:Config = new Config();

// for best performance, you must activated only the AR features which you will use.
_arSettings.hasGeo = true;
_arSettings.hasInstant = true;
_arSettings.hasIR = true;
_arSettings.hasObject = true;

if(AR.os == AR.ANDROID)
{
	// Android specific settings
	_arSettings.android.fullscreenMode = true;
}
else if(AR.os == AR.IOS)
{
	// iOS specific settings
	
	// you should create a close button in your html view.
	// This property will be removed in the final release.
	// We have put it here for the iOS side only so you can close the AR camera easily.
	_arSettings.btnExit = File.applicationDirectory.resolvePath("exit.png");
}

AR.config(_arSettings);
AR.launchAR("ARWorld/index.html");
```
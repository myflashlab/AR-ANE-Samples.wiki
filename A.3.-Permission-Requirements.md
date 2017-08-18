## Permission requirements ##

Before starting the AR experience in your app, you must make sure you have asked for the required permissions from your users.

The camera permission is always needed but the GPS permission is optional. If you are not planning to use GPS features of AR, you should not ask for its permission at all.

To ask for permissions, you should use [this ANE](http://www.myflashlabs.com/product/native-access-permission-check-settings-menu-air-native-extension/).

```actionscript
private function checkPermissions():void
{
	if(_permissionANE.check(PermissionCheck.SOURCE_CAMERA) == PermissionCheck.PERMISSION_GRANTED)
	{
		onCameraRequestResult(PermissionCheck.PERMISSION_GRANTED);
	}
	else
	{
		_permissionANE.request(PermissionCheck.SOURCE_CAMERA, onCameraRequestResult);
	}
	
	function onCameraRequestResult($state:int):void
	{
		if($state != PermissionCheck.PERMISSION_GRANTED)
		{
			trace("AR ANE needs Camera access to work properly");
			return;
		}
		
		if(AR.os == AR.ANDROID && _permissionANE.check(PermissionCheck.SOURCE_LOCATION) == PermissionCheck.PERMISSION_GRANTED)
		{
			onLocationRequestResult(PermissionCheck.PERMISSION_GRANTED);
		}
		else if(AR.os == AR.IOS && _permissionANE.check(PermissionCheck.SOURCE_LOCATION_WHEN_IN_USE) == PermissionCheck.PERMISSION_GRANTED)
		{
			onLocationRequestResult(PermissionCheck.PERMISSION_GRANTED);
		}
		else
		{
			if(AR.os == AR.ANDROID)
			{
				_permissionANE.request(PermissionCheck.SOURCE_LOCATION, onLocationRequestResult);
			}
			else if(AR.os == AR.IOS)
			{
				_permissionANE.request(PermissionCheck.SOURCE_LOCATION_WHEN_IN_USE, onLocationRequestResult);
			}
		}
	}
	
	function onLocationRequestResult($state:int):void
	{
		if($state != PermissionCheck.PERMISSION_GRANTED)
		{
			trace("AR ANE needs Location access to work properly");
			return;
		}
		
		trace("Cheers, All permissions are allowed for AR to work correctly.");
		
		goWithARNow();
	}
}
```
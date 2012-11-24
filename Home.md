Barcode/QR code reader AIR native extension, that uses the ZBar library. It uses Zbar 0.2 for Android and Zbar from http://code.google.com/p/qr-zbar-ane/ for iOS.   
## Usage:   
Get the .ane from zbar-ane/builddir/zbar.ane. Add this .ane to the native extensions used by your project.  
To use in ActionScript:
```actioncript
var zb:Zbar = new Zbar();
zb.scanCode( onQRCode ); // brings up the scanning camera view and starts scanning  
...   
private function onQRCode(statusCode:String,decodedTxt:String):void {   
// do something with the result   
}   
```   
Your app.xml file needs to have added this to the Android manifestAdditions:   
```xml
<uses-permission android:name="android.permission.CAMERA" />    
<uses-feature android:name="android.hardware.camera" android:required="false"/>    
<uses-feature android:name="android.hardware.camera.autofocus" android:required="false"/>   
<application>   
    <activity android:name="com.blogspot.visualscripts.activity.LaunchActivity" />   
    <activity android:name="com.blogspot.visualscripts.activity.CodeReaderActivity" />   
</application>   
```  
## Limitations:   
Does NOT support Android devices with only a front-facing camera e.g. Nexus 7. (This would raise the minimum requiement for the app to Android 2.3)   

## compiling   
.swc in Flash builder.    
   
.jar for Android:  
The Java project can be edited in Eclipse with Android developer tools installed   
(make sure that you compile it as a library project, so it generates a .jar file.).

iOS:  
See http://code.google.com/p/qr-zbar-ane/ 

Putting it together:  
- Import this project to Flash builder   
- Edit the FLEX_HOME property in build.xml, so it points to your Flex SDK.   
- Right click the build.xml file, then run As -> Ant build   
- Finally clean the Flash project, that uses this .ANE, so it notices the changes.   
See build.xml for details.  

## License:
No license. You do what you want with it. I'd be happy if you send me a message, if you found it useful.
This project uses the Zbar library from http://zbar.sourceforge.net/
The iOS part of the ANE is from http://code.google.com/p/qr-zbar-ane/
See the above mentioned sites for their own licenses.
Barcode/QR code reader AIR native extension, that uses the ZBar library. It uses Zbar 0.2 for Android and Zbar from http://code.google.com/p/qr-zbar-ane/ for iOS. 

If you want to test the Android code reader part quickly install the apk from https://github.com/matyasf/zbar-ane/blob/master/java/bin/ZbarANE.apk
  
## Usage:   
Download the .ane from https://github.com/matyasf/zbar-ane/blob/master/builddir/zbar.ane . Add this .ane to the native extensions used by your project.  
To use in ActionScript:
```actioncript
var zb:Zbar = new Zbar();
// On Android you can specify what to scan for, this reduces false positives and lowers scan time
zb.setConfig(ZbarSymbolType.ALL, ZbarSymbolSetting.ENABLE, 0); // disables everything
zb.setConfig(ZbarSymbolType.QRCODE, ZbarSymbolSetting.ENABLE, 1); // enable QR code scanning

zb.scanCode( onQRCode ); // brings up the scanning camera view and starts scanning  
...   
private function onQRCode(statusCode:String,decodedTxt:String):void {   
// do something with the result   
}   
```   
Your app.xml file needs to have this to the Android manifestAdditions:   
```xml
<uses-permission android:name="android.permission.CAMERA" />    
<uses-feature android:name="android.hardware.camera" android:required="false"/>    
<uses-feature android:name="android.hardware.camera.autofocus" android:required="false"/>   
<application>   
    <activity android:name="com.blogspot.visualscripts.activity.LaunchActivity" /> 
</application>   
```  

## Limitations:   
Requires Android 2.3 or higher. (minimum API level is 10)   
The camera view shuts down as soon as it performs a valid scan.   

## compiling   
.swc in Flash builder.    
   
.jar for Android:  
The Java project can be edited in Eclipse with Android developer tools installed   
(make sure that you compile it as a library project, so it generates a .jar file.).

iOS:  
See http://code.google.com/p/qr-zbar-ane/ 

Putting it together:  
- Edit the FLEX_HOME property in build.xml, so it points to your Flex SDK.   
- Make sure that Ant is installed, then go to the root folder and type "ant"       
See build.xml for details.  

## License:
No license. You do what you want with it. I'd be happy if you send me a message, if you found it useful.
This project uses the Zbar library from http://zbar.sourceforge.net/
The iOS part of the ANE is from http://code.google.com/p/qr-zbar-ane/
See the above mentioned sites for their own licenses.
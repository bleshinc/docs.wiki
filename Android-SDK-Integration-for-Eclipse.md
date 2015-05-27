## Eclipse

[Download Android SDK 2.0.1 for Eclipse](https://www.dropbox.com/s/kueku83k424f56y/BleshSDKLib_P201.zip?dl=0)

### Manifest Definitions

When using Eclipse, you should modify your application's AndroidManifest.xml file and add the following definitions for Blesh SDK. 

```
<!-- Tested against target SDK version -->
<uses-sdk
        android:minSdkVersion="18"
        android:targetSdkVersion="22" />

 <!-- Blesh SDK manifest definitons -->
 <!-- between application tags -->

  <activity android:name="com.blesh.sdk.activity.BleshMainActivity"
      android:exported="true" >
      <intent-filter>
          <category android:name="android.intent.category.DEFAULT" />
          <!--v2.0 only-->
          <action android:name="com.blesh.template.normal" />
          <action android:name="com.blesh.template.push" />
          <!--v2.0 only-->
      </intent-filter>
  </activity>
 
  <service
      android:name="com.blesh.sdk.classes.Blesh"
      android:enabled="true"
      android:exported="true" >
  </service>
 
  <receiver android:name="com.blesh.sdk.broadcastreceiver.BleshBootup" >
      <intent-filter>
          <action android:name="android.intent.action.BOOT_COMPLETED" />
      </intent-filter>
  </receiver>

  <receiver android:name="com.blesh.sdk.broadcastreceiver.BluetoothStatusChangeReceiver" >
      <intent-filter>
          <action android:name="android.bluetooth.adapter.action.STATE_CHANGED" />
      </intent-filter>
  </receiver>
 
  <service
      android:name="com.blesh.sdk.ibeacon.service.IBeaconService"
      android:enabled="true"
      android:exported="true"
      android:label="iBeacon" >
  </service>

  <service
      android:name="com.blesh.sdk.ibeacon.IBeaconIntentProcessor"
      android:enabled="true" >
  </service>

  <!-- Blesh SDK manifest definitons -->
  <!-- between application tags -->
```

### Project target
```
# project.properties
target=android-22
```

### Manifest Permisions

```
<!-- Blesh SDK required permissions -->

  <uses-permission android:name="android.permission.INTERNET" />
  <uses-permission android:name="android.permission.BLUETOOTH" />
  <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
  <uses-permission android:name="android.permission.WAKE_LOCK" />
  <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
  <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
  <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
  <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
  <uses-permission android:name="android.permission.READ_PHONE_STATE" />
  <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>

<!-- Blesh SDK required permissions -->
```
  

### Start

You can initialize Blesh anywhere you want within your application context.

* Keep in mind that optionalKey is optional while integrationId is NOT, both fields accept only String objects.
* Please also make sure your registered bundle/package name is correct. (ie:com.my.application)

```
public void startBlesh(String exampleUserId) {
    Intent blesh = new Intent(this, Blesh.class);
    blesh.putExtra("APIUser", "your_api_user");
    blesh.putExtra("APIKey", "your_api_key");
    blesh.putExtra("integrationType", "M");
    blesh.putExtra("integrationId", exampleUserId);
    blesh.putExtra("optionalKey", "some_optional_key");
    startService(blesh);
}
```

### Receiving Local Notifications

```
// Define a callback reference to be used by the Blesh service
// in order to push the user's action results to your application
BleshTemplateResult result = new BleshTemplateResult() {
    @Override
    public void bleshTemplateResultCallback(String actionType,
                                            String actionValue) {
        if (actionType != null && actionValue != null) {
            Log.i(TAG, "I received type:" + actionType + " value:"
                    + actionValue);
            // Check for the action type and value you want to use
            // You may wish to load a web page here using the action value
        } else {
            Log.w(TAG, "bleshTemplateResultCallback() result is empty!");
        }
    }
};

// Register your callback function, named as "result" for this example
BleshInstance.sharedInstance().setTemplateResult(result);
```
       


## Proguard

If you are using Proguard, add the following parameters to your Proguard config file(default is 'proguard-android.txt').

```
##----Blesh----##
-keep class com.blesh.sdk.** { *; }
##----OkHttp----##
-dontwarn rx.**
-dontwarn okio.**
-dontwarn com.squareup.okhttp.**
-keep class com.squareup.okhttp.** { *; }
-keep interface com.squareup.okhttp.** { *; }
##----Gson----##
-keepattributes Signature
-keepattributes *Annotation*
-keep class sun.misc.Unsafe { *; }
-keep class com.google.gson.examples.android.model.** { *; }
```
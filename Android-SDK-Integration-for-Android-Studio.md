### Important Notice:
### SDK version and dependency versions below may and will change over time as we release new versions pretty frequently. Please contact us for any inconvenience you are experiencing during SDK integration. Refer to our [changelog](https://github.com/bleshinc/docs/wiki/Blesh-Android-SDK-changelog) for a summary of differences between our releases.

## Android Studio

#### Importing Blesh Android SDK from JCenter

For a short duration, we won't be supporting JCenter imports. Please continue with the manual import guide below.
To do so, you must make sure all the dependencies are added in your build.gradle file, along with the required permissions in your AndroidManifest.xml file of your application module.

#### Manually importing the .aar file

[ ![Download](https://api.bintray.com/packages/blesh/maven/blesh-android-sdk/images/download.svg) ](https://bintray.com/artifact/download/blesh/maven/com/blesh/sdk/BSDK/2.6.2/BSDK-2.6.2.aar)

In Android Studio, go to **File->New->New Module** then select **Import .JAR/.AAR Package.** Choose BSDK-version-.aar you downloaded in the previous step. This should create a new library module, with nothing in it but the Blesh SDK only. Then you can simply import this module and add necessary dependencies in your application module's build.gradle.

Modify build.gradle of your application as shown below;

```
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    testCompile 'junit:junit:4.12'
    compile project(':BSDK-release')
    compile 'com.android.support:appcompat-v7:23.1.1'
    compile 'com.google.code.gson:gson:2.4'
    compile 'com.squareup.okhttp:okhttp:2.4.0'
    compile 'com.nostra13.universalimageloader:universal-image-loader:1.9.4'
    compile 'com.google.android.gms:play-services-ads:8.4.0'
}
```

If you encounter [this](https://github.com/square/okhttp/issues/1346) issue add the following option in build.gradle of your application module;

```
android {
    lintOptions {
        abortOnError false
    }
}
```

### Required Permissions as of Android 6.0

The manifest definitions below, will be automatically merged with your application module's manifest, once you import BSDK into project as shown above. However, one of the dangerous permissions that Blesh service is using to operate properly, ACCESS_COARSE_LOCATION that is, requires you to request for the permission at runtime from your users.

````
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.BLUETOOTH" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<!--dangerous permissions - runtime access-->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />

<uses-feature android:name="android.hardware.bluetooth_le" android:required="false"/>
````

If you are not familiar with how to do that, please refer to our [Blesh Android 6.0 Permissions Guide](https://github.com/bleshinc/docs/wiki/Blesh-Android-6.0-Permissions-Guide) page or see [example application](https://github.com/bleshinc/docs/tree/master/BleshExampleProject). 
Setting **android:required="false"** for the bluetooth_le feature, ensures your application will be installed on older devices, even if they don't support bluetooth_le which is required for Blesh service. In this case, Blesh service won't be available to those users, yet the rest of your application should continue working as usual.

### Start

We recommend implementing the following function and using it with your provided credentials.

* Keep in mind that optionalKey is optional while integrationId is not, both fields accept only String objects.
* Please also make sure your registered bundle/package name is correct. (ie:com.my.application)
* integrationId - some unique id in case you'd prefer to customize your content for your users

```
public void startBlesh(String apiUser, String apiKey, String integrationId) {
        startService(new BleshIntent.Builder(apiUser, apiKey, integrationId).optionalKey("M").getIntent(this));
}

```

_Now you can call this function from anywhere within your application context, please note that some parameters are optional._

### Receiving Local Broadcasts
We will be using local broadcasts as of SDK version 2.6+ to inform your application for the user interactions, once they receive a template via an assigned beacon and interract with it.

Add the broadcast receiver below into an Activity you'd want to receive the broadcasts from Blesh template results.
```
private BroadcastReceiver bleshTemplateResultReceiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        if(intent.getAction().equals(BleshConstant.BLESH_TEMPLATE_RESULT_ACTION)) {
            Log.w(TAG, "received action type:" + intent.getStringExtra(BleshConstant.BLESH_ACTION_TYPE));
            Log.w(TAG, "received action value:" + intent.getStringExtra(BleshConstant.BLESH_ACTION_VALUE));
        }
    }
};
```
Don't forget to register and unregister the receiver in your Activity's ```onResume``` and ```onPause``` methods.
```
@Override
public void onPause() {
    LocalBroadcastManager.getInstance(this).unregisterReceiver(bleshTemplateResultReceiver);
    super.onPause();
}

@Override
protected void onResume() {
    LocalBroadcastManager.getInstance(this).registerReceiver(bleshTemplateResultReceiver, new IntentFilter(BleshConstant.BLESH_TEMPLATE_RESULT_ACTION));
    super.onResume();
}
```
       


## Proguard

If you are using Proguard, add the following parameters to your Proguard config file(default is 'proguard-android.txt').

```
##----Blesh----##
-keep class com.blesh.sdk.** { *; }
-keepattribute InnerClasses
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
##----universal-image-loader----##
-keep class com.nostra13.universalimageloader.** { *; }
```
## Android Studio

[ ![Download](https://api.bintray.com/packages/blesh/maven/blesh-android-sdk/images/download.svg) ](https://bintray.com/blesh/maven/blesh-android-sdk/_latestVersion)

Import Blesh Android SDK from JCenter

build.gradle of your application

```
dependencies {
     compile 'com.blesh.sdk:BSDK:2.0.0'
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


## Eclipse

We recommend you to use Android Studio if you are starting a new project. Dependency control is significantly more convenient when using Android Studio with gradle build system. See our [Eclipse guide](https://github.com/bleshcom/sdk/wiki/Android-SDK-Integration-for-Eclipse) if you want to integrate Blesh SDK into an existing Eclipse application.
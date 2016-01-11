### Important Notice:
### SDK version and dependency versions below may not reflect recent changes we have implemented for Android 6.0 Runtime Permissions. Please contact us for any inconvenience you are experiencing during SDK integration.

## Android Studio

#### Importing Blesh Android SDK from JCenter

Add dependency shown below in the build.gradle of your application module;

```
dependencies {
     compile 'com.blesh.sdk:BSDK:2.0.3'
}
```

#### Manually importing the .aar file

Modify build.gradle of your application as shown below;

```
repositories {
    flatDir {
        dirs 'libs'
    }
}

dependencies {
    compile fileTree(dir: 'libs')
    compile 'com.android.support:appcompat-v7:22.2.1'
    compile 'com.google.code.gson:gson:2.3.1'
    compile 'com.squareup.okhttp:okhttp:2.4.0'
    compile 'com.nostra13.universalimageloader:universal-image-loader:1.9.4'
    compile 'com.google.android.gms:play-services-location:7.5.0'
    compile 'com.blesh.sdk:BSDK203@aar'
}

```

_*Hint: Do not forget to copy BSDK-version-.aar file to your libs folder._

If you encounter [this](https://github.com/square/okhttp/issues/1346) issue add the following option in build.gradle of your application module;

```
android {
    lintOptions {
        abortOnError false
    }
}
```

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

## Eclipse

We recommend you to use Android Studio if you are starting a new project. Dependency control is significantly more convenient when using Android Studio with gradle build system. See our [Eclipse guide](https://github.com/bleshcom/sdk/wiki/Android-SDK-Integration-for-Eclipse) if you want to integrate Blesh SDK into an existing Eclipse application.
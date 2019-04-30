# Prerequisites
* BleshSDK minSdkVersion is 16
* BleshSDK targetSdkVersion is 28
* BleshSDK does not operate below API level 18 (Android 4.3)

# Important Notice for BleshSDK v3.x.x Users
Those developers who had integrated previous versions of BleshSDK (before 4.x.x) should **remove all BleshSDK related code from their project** and make a new integration from scratch.

# Intergation Steps
## 1. Add BleshSDK to Your Project
### JCenter
Add dependency to your App's build.gradle

```gradle
apply plugin: 'com.android.application'
...

dependencies {
    ...
    implementation 'com.blesh.sdk:sdk:4.1.1'
    ...
}
``` 

## 2. Permissions

In order to make use of BleshSDK features properly, you need to get the following permissions from your users after your application is installed. 

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2.1 Location Permission </summary> <br>

BleshSDK uses Bluetooth Low Energy (BLE) operations which requires location permission by default. BleshSDK needs to detect beacons and geofences even when the app is at background or killed. 

BleshSDK does NOT ask for location permission. You should ask for it whenever you need and should call BleshSDK method in onRequestPermissionsResult in your Activity as below.

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Kotlin </summary><br>

```kotlin
    override fun onRequestPermissionsResult(requestCode: Int, permissions: Array<String>, grantResults: IntArray) {
        BleshSDK.onRequestPermissionsResult(requestCode, permissions, grantResults)
    }
```
</details>

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Java </summary><br>

```java

    @Override
    public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);

        BleshSDK.onRequestPermissionsResult(requestCode, permissions, grantResults);
    }
```
</details>
<br>

!!! **Runtime Location permission** is **required** for the devices with **Android version 6.0 (API level 23) and above.**
</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2.2 Notification Permission </summary><br>

BleshSDK sends local notifications to your users. In order to receive them, receiving notifications for your application must not be disabled by the user in the application settings.
</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2.3 Photo Add Permission </summary> <br>

BleshSDK is able to take snapshot of a promotion shown on the screen and save it into the Photo Gallery. BleshSDK asks for **WRITE_EXTERNAL_STORAGE** runtime permission when needed. BleshSDK never asks for the permission again if the user denies it.

No need to ask for this permission beforehand. 
</details>

## 3. Configuration

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.1 Credentials </summary> <br>

In order to initialize BleshSDK in your application, you need to have an appKey provided by Blesh Platform. If you do not have an appKey please send an e-mail to [sdk[at]blesh.com](mailto:sdk@blesh.com) address and we will contact you immediately.

If you already have an appKey, continue to this guide.

Open your application's AndroidManifest and paste the following code.

```xml
...

      <!-- Blesh SDK -->
        <meta-data
            android:name="com.blesh.sdk.appKey"
            android:value="@string/blesh_sdk_app_key" />
        <meta-data
            android:name="com.blesh.sdk.notificationSmallIcon"
            android:resource="@drawable/small_notification_icon_of_your_app" />
        <meta-data
            android:name="com.blesh.sdk.notificationColor"
            android:resource="@color/notification_color_of_your_app" /> <!-- E.g., colorPrimary -->
        <!-- Blesh SDK -->

    </application>
</manifest>
```
</details>
<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2 Proguard </summary> <br>
BleshSDK's proguard rules will be consumed by your app automatically if you enable proguard.

</details>

## 4. Integration Details

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4.1 Initialize </summary> <br>

In order to continue to receive notifications even when the app is **killed/not running in the background**, invoking Blesh initialization method does not require the application to be in the foreground.Firstly, Blesh application context set should be done in your application's Application class and then initialize it where you want to start BleshSDK(e.g MainActivity).

IntegrationId and OptionalKey values are optional. IntegrationId field is for the unique subscriber token. You can give any information which makes the subscriber unique in your application’s understanding. Optional Key parameters are supplementary parameters reserved for future reference.

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Kotlin</summary><br>

**Application Class**
```kotlin
class MyApplicationClass : Application() {

    override fun onCreate() {
        super.onCreate()

        //Set application only in Application class!
        BleshSDK.application(this)
    }
}
```
**Activity**
```kotlin
class MyActivity : Activity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        //integrationId, optionalKey and pushToken are optional
        BleshSDK.integrationId("INTEGRATION_ID")
                .optionalKey("OPTIONAL_KEY")
                .pushToken("PUSH_TOKEN")
                .initialize()
    }
}
```
</details>

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Java</summary><br>

**Application class**
```java
public class MyApplicationClass extends Application {

    @Override
    public void onCreate() {
        super.onCreate();

        //Set application only in Application class!
        BleshSDK.application(this);
    }
}
```

**Activity**
```java
public class MyActivity extends Activity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        //integrationId, optionalKey and pushToken are optional
        BleshSDK.INSTANCE
                .integrationId("INTEGRATION_ID")
                .optionalKey("OPTIONAL_KEY")
                .pushToken("PUSH_TOKEN")
                .initialize();
    }
}
```

</details><br>

Define your Application Class name in your Android Manifest

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; AndroidManifest</summary><br>

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    package="com.myapp">

    <application
        android:name=".MyApplicationClass"
...
```
</details><br>

</details>
<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4.2 User Interactions (Optional)</summary> <br>

BleshSDK provides information about user interaction after user clicked on the notification. Once the user receives notification and opens it; BleshSDK informs your app that the user has interacted with your content. In order to receive this information, implement the BroadcastReceiver class below.

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Kotlin </summary><br>

```kotlin
class BleshUserInteractionReceiver : BroadcastReceiver() {

    override fun onReceive(context: Context?, intent: Intent?) {
        if (intent?.action == ACTION) {
            val actionType: String = intent.getStringExtra(ACTION_TYPE)
            val actionValue: String = intent.getStringExtra(ACTION_VALUE)
            val actionFeedbackValue: String = intent.getStringExtra(ACTION_FEEDBACK_VALUE)
        }
    }

    companion object {
        const val ACTION = "com.blesh.sdk.action.USER_INTERACTION"
        const val ACTION_TYPE = "com.blesh.sdk.USER_INTERACTION_ACTION_TYPE"
        const val ACTION_VALUE = "com.blesh.sdk.USER_INTERACTION_ACTION_VALUE"
        const val ACTION_FEEDBACK_VALUE = "com.blesh.sdk.USER_INTERACTION_ACTION_FEEDBACK_VALUE"
    }
}
```
</details>
<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Java </summary><br>

```java
public class BleshUserInteractionReceiver extends BroadcastReceiver {

    @Override
    public void onReceive(Context context, Intent intent) {
        String ACTION = "com.blesh.sdk.action.USER_INTERACTION";
        String ACTION_TYPE = "com.blesh.sdk.USER_INTERACTION_ACTION_TYPE";
        String ACTION_VALUE = "com.blesh.sdk.USER_INTERACTION_ACTION_VALUE";
        String ACTION_FEEDBACK_VALUE = "com.blesh.sdk.USER_INTERACTION_ACTION_FEEDBACK_VALUE";

        if (intent.getAction() != null && intent.getAction().equals(ACTION)) {
            String actionType = intent.getStringExtra(ACTION_TYPE);
            String actionValue = intent.getStringExtra(ACTION_VALUE);
            String actionFeedbackValue = intent.getStringExtra(ACTION_FEEDBACK_VALUE);
        }
    }
}
```
</details><br>

Add receiver in your Android Manifest

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Android Manifest </summary><br>

```xml
...

    <application
        android:name=".MyApplicationClass"

...

 <!-- Blesh SDK -->
        <receiver
            android:name=".BleshUserInteractionReceiver"
            android:exported="false">
            <intent-filter>
                <action android:name="com.blesh.sdk.action.USER_INTERACTION" />
            </intent-filter>
        </receiver>
...
```
</details>
</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4.3 Remote Notifications</summary> <br>

**ATTENTION!** 
If we have agreed on sending remote notifications, you must implement the methods below. If we did not talk about this issue yet, please skip this part.

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Kotlin </summary><br>

**FirebaseMessagingService class**
```kotlin

override fun onMessageReceived(remoteMessage: RemoteMessage?) {
    //...
    // Check if message contains a data payload.
    remoteMessage?.data?.isNotEmpty()?.let {
        Log.d(TAG, "Message data payload: " + remoteMessage.data)

        BleshSDK.onRemoteMessageDataReceived(remoteMessage.data)
    }
    //...
}

//...
override fun onNewToken(token: String?) {
    Log.d(TAG, "Refreshed token: $token")

    token?.let { BleshSDK.pushToken(it) }
}
//...
```
</details>
<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Java </summary><br>

**FirebaseMessagingService class**
```java

@Override
public void onMessageReceived(RemoteMessage remoteMessage) {
    //...
    // Check if message contains a data payload.
    if (remoteMessage.getData().size() > 0) {
        Log.d(TAG, "Message data payload: " + remoteMessage.getData());

        BleshSDK.onRemoteMessageDataReceived(remoteMessage.getData());
    }
    //...
}

//...
@Override
public void onNewToken(String token) {
    Log.d(TAG, "Refreshed token: " + token);

    BleshSDK.INSTANCE.pushToken(token);
}
//...
```
</details>
</details>

## 5. Run your App!
Everyting is alright if you see "_BleshSDK v4.x.x initialized successfully!_" in the logs.

***
**Attention Please!**
1. BleshSDK uses AndroidX libraries. If you get build error, try to **Migrate to AndroidX** and add the definitions below in your **gradle.properties** file of your project.

```properties
android.enableJetifier=true
android.useAndroidX=true
```
Please refer to [ Migrating to AndroidX](https://developer.android.com/jetpack/androidx/migrate) for more information!

2. Latest Kotlin version causes the following error: 
> More than one file was found with OS independent path 'META-INF/atomicfu.kotlin_module

The temporary solution is to add the following code in your app's build.gradle file

```groovy
android {
    ...   
    packagingOptions {
        exclude 'META-INF/*.kotlin_module'
    }
}
```

## 6. Share an APK with Blesh
Once you have completed the integration, please share an APK with us. We will check and approve if everything works properly with the integration before you publish your release to the Google Play Store. Thanks!
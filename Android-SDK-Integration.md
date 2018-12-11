## Migration from previous versions (3.x.x) of Blesh SDK
Remove all BleshSDK related code from your project and make an integration from scratch.

### Prerequisites
BleshSDK's minSdkVersion is 16 and it does not operate below API level 18 (Android 4.3). Also, our targetSdkVersion is 28.

## 1. Add BleshSDK to Your Project
### JCenter
Add dependency to your App's build.gradle

```gradle
apply plugin: 'com.android.application'
...

dependencies {
    ...
    implementation '' // TBA
    ...
}
``` 

## 2. Permissions

In order to operating BleshSDK features properly, you need to get some permissions from the user after your application is installed. 

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2.1 Location Permission </summary> <br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; BleshSDK uses Bluetooth Low Energy (BLE) operations which requires location permission by default. BleshSDK needs to detect beacons and geofences even when the app is at background or killed. 

BleshSDK asks Location Permission itself once when SDK is initialized for the first time. **In case of denial of the permission**, **you have to ask for permission to your users** in order to continue to use BleshSDK.

**Runtime Location permission** is **required** for the devices that Operating System version is **Android 6.0 (API level 23) and above.**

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
BleshSDK's proguard rules will be consumed by your app automatically if proguard is enabled for your app.

</details><br>

## 4. Integration Details

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4.1 Initialize </summary> <br>

In order to continue to receive notifications even when the app is **killed/not running in the background**, invoking Blesh initialization method does not require the application to be in the foreground. Blesh initialization method must be called in your application's Application class.

IntegrationId and OptionalKey values are optional. IntegrationId field is for the unique subscriber token. You can give any information which makes the subscriber unique in your application’s understanding. Optional Key parameters are supplementary parameters reserved for future reference.

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Kotlin</summary><br>

```kotlin
...
class MyApplicationClass : Application() {

    override fun onCreate() {
        super.onCreate()

        // with Integration Id and Optional Key
        BleshSDK.application(this)
                .integrationId("INTEGRATION_ID")
                .optionalKey("OPTIONAL_KEY")
                .initialize()
    }
}
...
```

```kotlin
// with one of them
        BleshSDK.application(this)
                .integrationId("INTEGRATION_ID")
                .initialize()
```

```kotlin
// with none of them
        BleshSDK.application(this).initialize()
```

</details>

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Java</summary><br>

```java
public class MyApplicationClass extends Application {

    @Override
    public void onCreate() {
        super.onCreate();

        // with Integration Id and Optional Key
        BleshSDK.application(this)
                .integrationId("INTEGRATION_ID")
                .optionalKey("OPTIONAL_KEY")
                .initialize();
    }
}
```

```java
// with one of them
        BleshSDK.application(this)
                .integrationId("INTEGRATION_ID")
                .initialize();
```

```java
// with none of them
        BleshSDK.application(this).initialize();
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
<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4.2 User Interactions </summary> <br>

BleshSDK provides information about user interaction after user clicked on the notification. Once the user receives notification and opens it; BleshSDK informs your app that the user has interacted with your content. In order to receive this information, implement the BroadcastReceiver class below.

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Kotlin </summary><br>

```kotlin
class BleshUserInteractionReceiver : BroadcastReceiver() {

    override fun onReceive(context: Context?, intent: Intent?) {

        if (intent?.action == BleshConstants.BLESH_USER_INTERACTION) {
            val action = intent.getParcelableExtra<Action>(BleshConstants.BLESH_USER_INTERACTION_ACTION)

        }
    }
}
```

</details>
<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Java </summary><br>

```java
public class BleshUserInteractionReceiver extends BroadcastReceiver {

    @Override
    public void onReceive(Context context, Intent intent) {

        if (intent.getAction() != null && intent.getAction().equals(BleshConstants.BLESH_USER_INTERACTION)) {
            Action action = intent.getParcelableExtra(BleshConstants.BLESH_USER_INTERACTION_ACTION);

        }
    }
}
```

</details><br>

Add receiver in your Android Manifest

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Android Manifest </summary><br>

```xml
...

   <uses-permission android:name="com.blesh.sdk.USER_INTERACTION" />

    <application
        android:name=".MyApplicationClass"

...

 <!-- Blesh SDK -->
        <receiver
            android:name=".BleshUserInteractionReceiver"
            android:exported="false">
            <intent-filter>
                <action android:name="com.blesh.sdk.USER_INTERACTION" />
            </intent-filter>
        </receiver>
...
```
</details>
</details>

## 5. Share an APK with Blesh
Once you completed the integration, please share an APK with us. We will check and approve if everything works properly with the integration before you publish your release to the Google Play Store. Thanks!
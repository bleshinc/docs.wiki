## 1. Download BleshSDK

We suggest you to use Cocoapods to easily download and integrate BleshSDK into your application, as described in section 1.1. However you can manually download and integrate BleshSDK, as described in section 1.2.

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1.1 Cocoapods Integration</summary>
<br>

1. You can add the following line to your podfile.

* If your application is an ad publisher on Blesh Platform, add the following line into your podfile.

```
pod 'BleshSDK', :git => 'https://github.com/bleshcom/BleshSDKPod.git', :branch => 'ads'
```

* If your application is **NOT** an ad publisher on Blesh Platform, add the following line into your podfile.

```
pod 'BleshSDK', :git => 'https://github.com/bleshcom/BleshSDKPod.git', :branch => 'master'
```

2. Then, run the following command in your terminal:

```
pod install
```

3. After installing a pod, please make sure to open your project using .xcworkspace extension.
<br><br>
</details>


<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1.2 Manual Integration </summary> <br>

1. You can download BleshSDK.framework from the address below.

*  If your application is an ad publisher on Blesh Platform, please use the link below:

```
https://github.com/bleshcom/BleshSDKPod/tree/ads
```
*  If your application is **NOT** an ad publisher on Blesh Platform, please use the link below:

```
https://github.com/bleshcom/BleshSDKPod
```

2. Import BleshSDK.framework in your Xcode project. A sample screenshot is given below.

![](http://www.blesh.com/wp-content/uploads/2016/08/BleshSDKframework.png)

</details>
<br>


#### *PLEASE NOTE:
1. If your application is an ad publisher on Blesh Platform, then BleshSDK collects IDFA from the device, in full compliance with the Apple [requirements](https://support.apple.com/en-us/HT205223).
2. If your application is an ad publisher on Blesh Platform, then make sure that you declare that "your app uses IDFA" on App Store Connect. Otherwise, your app may be rejected on review.
<br><br>

## 2. Import BleshSDK

For using BleshSDK on your project, you must import BleshSDK to your project and **also need to import those required frameworks to your project, as well.**


<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2.1 Import BleshSDK </summary>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Swift </summary> <br>

For this step you need to have Bridging Header file, If you don't have it, Create new Bridging header. And add below code. <br>

```objc
#import <BleshSDK/Blesh.h>
```

<img src="https://github.com/bleshinc/docs/blob/master/src/swiftBridgingHeader.gif"/><br>
</details>

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Objective-C </summary> <br>

You can import BleshSDK any class on project.

```objc
#import <BleshSDK/Blesh.h>
```

</details>
</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2.2 Other Frameworks </summary> <br>

You need to import the following frameworks into your project for a successful integration. Please check your project for the existence of the frameworks and import the missing ones.

* Accelerate.framework
* AudioToolBox.framework
* CoreBluetooth.framework
* CoreGraphics.framework
* CoreLocation.framework
* CoreTelephony.framework
* Photos.framework
* SystemConfiguration.framework
* UserNotifications.framework
* AdSupport.framework (**only if your application is an ad publisher on Blesh Platform**)

Please note that if your application is an ad publisher on Blesh Platform, then make sure that you declare that "your app uses IDFA" on App Store Connect. Otherwise, your app may be rejected on review.


</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2.3 Blesh Notification Sound </summary> <br>

BleshSDK uses its own special notification sound. For this special sound, you have to download [BleshNotification.caf](https://www.dropbox.com/s/uex2pnkhgyid02e/BleshNotification.caf?dl=0) and include it in your resources. It will appear as below.

![](http://www.blesh.com/wp-content/uploads/2016/08/sound.png)<br>
</details>

## 3. Permissions

In order to provide proper notifications and proper beacon tracking, you need to get some permission from the application user, after your application is installed. Per iOS User guides, applications can ask for required permissions with their own sentences. The permissions can be configured in Info.plist file.


<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.1 Location Permission </summary> <br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; BleshSDK uses iBeacon protocol which requires location permission by default. BleshSDK needs to detect beacons and geofences even when the app is at background or killed. Therefore you have to ask for "Always usage of location" to your users.

Until iOS 11, when the users give permission for location usage, it was considered as "Always" and applications could use the location when they are killed or at background.

After iOS 11, the rules have changed and users were able to give location usage permission only when the application is in use. As a result, for iOS v11 and later, applications have to ask for two different types of location permissions: WhenInUse or AlwaysAndWhenInUse.

For backward compatibility, your application should include all three descriptors given below for location permission, which are explained in the next section. 
* <key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
* <key>NSLocationWhenInUseUsageDescription</key>
* <key>NSLocationAlwaysUsageDescription</key>


</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2 Notification Permission </summary> <br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; BleshSDK sends local notifications to your users. Therefore, in order to receive these notifications, users should give "Notification Permission".

</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.3 Photo Add Permission </summary> <br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; BleshSDK is able to take snapshot of a promotion shown on the screen and save it into the Photo Album. Users are asked for Photo Add Permission before accessing the album.

</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.4 Bluetooth Usage Permission </summary> <br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BleshSDK uses iBeacon protocol which requires bluetooth permission after iOS 13.

</details>

## 4. Configuration


<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4.1 Credentials </summary> <br>

In order to start/initialize BleshSDK in your application, you need to have an appKey provided by Blesh Platform. If you do not have an appKey please send an e-mail to [sdk[at]blesh.com](mailto:sdk@blesh.com) address and we will contact you immediately.

If you already have an appKey, continue to this guide.

In the Project Navigator, right click on "Info.plist", and "Open as" → "Source Code" and paste the following code.

```
	<key>Blesh</key>
	<dict>
		<key>appKey</key>
		<string><# insert app key #></string>
	</dict>
```

</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4.2 Permissions </summary> <br>

The need and use of permissions in BleshSDK is described in previous section. You can configure permission settings in Info.plist file. In this section, we will show where and how to apply the configuration for necessary permissions.

Applications have to inform the users about the usage of the required permissions. In this section, we will present you some description samples in order to give you an idea.


<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4.2.1 Location Permission </summary> <br>

In the description field of location permission entries, we advice you to encourage your users to allow "Always use my location", in order to have a better performance of the system. In the below subsections, we provide some sample description text. Please check and consider them.

Please note that, with IOS version 11, applications must include all of the below 3 descriptors in their Info.plist file for backward compatibility with older OS versions.

#### Always And When In Use

This descriptor is used for IOS 11 and later. Provides permission for both when in use and when killed.

Sample Text: "This application uses your location in order to inform you about interesting offers nearby. We advice you to choose Always option to get the offers even when you are not using the application!"

You can insert it into your Info.plist file in the following syntax.

```
<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string><# insert always and when in use usage description text #></string>
```

#### Always

This descriptor is used for IOS 10 and before versions. Provides permission for both when in use and when killed.

Sample Text: "This application uses your location in order to inform you about interesting offers nearby. We advice you to choose Always option to get the offers even when you are not using the application!"

You can insert it into your Info.plist file in the following syntax.

```
    <key>NSLocationAlwaysUsageDescription</key>
    <string><# insert always usage description text #></string>
```


#### When In Use

This descriptor is used in all IOS versions. Provides permission for only when the application is in use. We advice you to warn your users about very low performance on receiving nearby offers.

Text: “This application uses your location in order to inform you about interesting offers nearby. Allowing location when in use only may result in poor performance in finding nearby offers!”

You can insert it into your Info.plist file in the following syntax.

```
<key>NSLocationWhenInUseUsageDescription</key>
<string><# insert when in use usage description text #></string>
```


<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4.2.1.1 Code </summary><br>
Here you find an aggregation of lines given above. You can use this block and then replace the text fields.
In the Project Navigator, right click on "Info.plist", and "Open as" → "Source Code" and paste the following code.

```
    <key>NSLocationAlwaysUsageDescription</key>
    <string><# insert always usage description text #></string>
    <key>NSLocationWhenInUseUsageDescription</key>
    <string><# insert when in use usage description text #></string>
    <key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
    <string><# insert always and when in use usage description text #></string>
```

</details>
</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4.2.2 Photo Usage Permission </summary>

#### Photo Library Usage or Add Usage Description

In some kind of campaigns, users are required to save the screenshot image to their photo library in order to redeem it later (e.g. promotion code campaigns). BleshSDK enables this operation with a screenshot button on the campaign images. Therefore, the app must have Photo Library Usage and Add Usage permission to save the screenshot image. Thus, you need to add description for this permission. If you have any doubt about this description please contact us. Also you can use text below.

Text: “This application requires this permission for saving screenshots of campaign images to your Photo Library”

```
    <key>NSPhotoLibraryUsageDescription</key>
    <string><# insert photo library usage description #></string>
    <key> NSPhotoLibraryAddUsageDescription </key>
    <string><# insert photo add usage description text #></string>
```

</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4.2.3 Bluetooth Usage Permission </summary>

#### Bluetooth Usage Description

This keyword need to implement after iOS 13.

Text: “Your app uses bluetooth to receive notifications from nearby devices.”

```
    <key>NSBluetoothAlwaysUsageDescription</key>
    <string><# insert bluetooth usage description #></string>
```

</details><br>
</details>
</details>


<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4.3 Important Notes </summary> <br>

Sometimes, while application is automatically processed, App Store Connect may reject the binary stating missing '**NSBluetoothPeripheralUsageDescription**' key. Although users will never be presented with this permission since our SDK currently does not use Peripheral API, the following can be added to the info.plist file for convenience.

```
Key: NSBluetoothPeripheralUsageDescription
Value: “Your app uses bluetooth to receive notifications from nearby devices.”
```

Please also note that BleshSDK **does not require** any **Background Mode** under Application Capabilities. Beacon and geofence monitoring does **NOT** require **'Location Updates'** as a **Background Mode**, please be aware that mistakenly selecting this option can result in **Apple rejecting your application**.

</details>

## 5. Integration Details


<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.1 Initialize </summary> <br>

In order to continue to receive notifications even when the app is **killed/not running in the background**, invoking Blesh initialisation method should not require the application to be in the foreground. Please note that best practice is initialising Blesh under **applicationDidFinishLaunchingWithOptions** in the app delegate.

IntegrationId and OptionalKey values are optional. IntegrationId field is for the unique subscriber token. You can give any information which makes the subscriber unique in your application’s understanding. Optional Key parameters are supplementary parameters reserved for future reference.

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Swift</summary><br>

```swift
// with Integration Id and Optional Key
Blesh.sharedInstance().integrationId("BleshIntegrationId").optionalKey("BleshOptionalKey").initBlesh { (<#Bool#>) in
            <#code#>
        }
```

```swift
// with one of them
Blesh.sharedInstance().integrationId("BleshIntegrationId").initBlesh { (<#Bool#>) in
            <#code#>
        }
```

```swift
// none of them
Blesh.sharedInstance().initBlesh { (<#Bool#>) in
            <#code#>
        }
```

</details>

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Objective-C</summary><br>

```objc
// with Integration Id and Optional Key
[[[[Blesh sharedInstance] integrationId: @"BleshIntegrationId"] optionalKey: @"BleshOptionalKey"] initBlesh:^(BOOL success) {
        <#code#>
    }];
```

```objc
// with one of them
[[[Blesh sharedInstance] integrationId: @"BleshIntegrationId"] initBlesh:^(BOOL success) {
        <#code#>
    }];
```

```objc
// none of them
[[Blesh sharedInstance] initBlesh:^(BOOL success) {
        <#code#>
    }];

```

</details><br>

</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.2 Permissions </summary> <br>

In order to continue to receive notifications BleshSDK needs to be notified about changed permissions. After Sdk 4.0.7 Blesh does not ask permissions, you need to ask location and notication permission. Application side need to ask. 

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.2.1 Location Permission </summary> <br>


<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Swift</summary><br>

```swift
extension ViewController: CLLocationManagerDelegate {
    func locationManager(_ manager: CLLocationManager, didChangeAuthorization status: CLAuthorizationStatus) {
        Blesh.sharedInstance().locationManagerDidChange(status)
    }
}
```

</details>

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Objective-C</summary><br>

```objc
- (void)locationManager:(CLLocationManager *)manager didChangeAuthorizationStatus:(CLAuthorizationStatus)status {
    [Blesh.sharedInstance locationManagerDidChangeAuthorizationStatus: status];
}  
```

</details><br>
</details>
<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.2.2 Notification Permission </summary> <br>


<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Swift</summary><br>

```swift
UNUserNotificationCenter.current().requestAuthorization(options: [.badge, .alert, .sound]) { (granted, err) in
        Blesh.sharedInstance().userNotificationStatusChanged()
}
```

</details>

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Objective-C</summary><br>

```objc
UNUserNotificationCenter* center = [UNUserNotificationCenter currentNotificationCenter];
[center requestAuthorizationWithOptions:(UNAuthorizationOptionAlert + UNAuthorizationOptionBadge + UNAuthorizationOptionSound) completionHandler:^(BOOL granted, NSError * _Nullable error) {
    if (granted) {
        [Blesh.sharedInstance userNotificationStatusChanged];
    }
}];
```

</details><br>

</details>
</details>
<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.3 Notification </summary>

**BleshSDK needs to be notified about incoming notification interactions.**

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.3.1 Local Notifications </summary><br>

The following must be implemented on below methods:

```swift

func userNotificationCenter(_ center: UNUserNotificationCenter, didReceive response: UNNotificationResponse, withCompletionHandler completionHandler: @escaping () -> Void)

```

And also The following method must be implemented on project for showing notification on foreground.

```swift
func userNotificationCenter(_ center: UNUserNotificationCenter, willPresent notification: UNNotification, withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void) {
        completionHandler([.alert,.sound])
    }
```

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Swift </summary> <br>

```swift
@available(iOS 10.0, *)
func userNotificationCenter(_ center: UNUserNotificationCenter, didReceive response: UNNotificationResponse, withCompletionHandler completionHandler: @escaping () -> Void) {
    Blesh.sharedInstance().bleshReceivedUNNotificationResponse(response)
    completionHandler()
}
@available(iOS 10.0, *)
func userNotificationCenter(_ center: UNUserNotificationCenter, willPresent notification: UNNotification, withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void) {
    completionHandler([.alert,.sound])
}
```

</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Objective-C </summary> <br>

```objc

//Called when a notification is delivered when in background or closed
- (void)userNotificationCenter:(UNUserNotificationCenter *)center didReceiveNotificationResponse:(UNNotificationResponse *)response withCompletionHandler:(void (^)())completionHandler{

    [[Blesh sharedInstance] bleshReceivedUNNotificationResponse:response];
    completionHandler();

}

//Called when a notification is delivered to a foreground app.
- (void)userNotificationCenter:(UNUserNotificationCenter *)center willPresentNotification:(UNNotification *)notification withCompletionHandler:(void (^)(UNNotificationPresentationOptions))completionHandler {

    completionHandler(UNNotificationPresentationOptionAlert | UNNotificationPresentationOptionSound);
}

```
</details><br>


</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.3.2 Remote Notifications </summary><br>

If we have agreed on sending remote push notifications, you must implement these methods. If we did not talk about this issue yet, please skip this part.

You must open Background Modes for Remote Notifications on Capabilities.
![](https://github.com/bleshinc/docs/blob/master/src/remoteNotification.png)


The following must be implemented for receiving remote notification on methods below:

```objc
application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo;
application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult result))completionHandler;
```

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Swift </summary> <br>


```swift
func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
    Blesh.sharedInstance().bleshReceivedRemoteNotification(userInfo) { (result) in
        completionHandler(result)
    }
}

// This method for backward compatibility for devices prior to iOS 10
func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any]) {
    Blesh.sharedInstance().bleshReceivedRemoteNotification(userInfo)
}
```
</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Objective-C </summary> <br>

```objc
-(void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler {
    [[Blesh sharedInstance] bleshReceivedRemoteNotification: userInfo fetchCompletionHandler:^(UIBackgroundFetchResult result) {
        completionHandler(result);
    }];
}

// This method for backward compatibility for devices prior to iOS 10
-(void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo {
    [[Blesh sharedInstance] bleshReceivedRemoteNotification: userInfo];
}
```

</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.3.2.1 Device Token </summary><br>

The following method must be implemented on didRegisterForRemoteNotificationsWithDeviceToken for BleshSDK to notify about device token:

```objc
- (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken
```

<details><summary> Swift </summary><br>

```swift
func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
    Blesh.sharedInstance().bleshReceivedDeviceToken(deviceToken)
}
```

</details>
<details><summary> Objective-C </summary><br>

```objc
-(void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken {
    [[Blesh sharedInstance] bleshReceivedDeviceToken: deviceToken];
}
```

</details>
</details><br>
</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.3.3 Backward Compatibility </summary> <br>


The following should also be implemented in Application Delegate.

<details> <summary> Swift </summary> <br>

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {

    guard let options = launchOptions else {
        return true
    }
    if let notification = options[UIApplicationLaunchOptionsKey.localNotification] as? UILocalNotification {
        Blesh.sharedInstance().bleshReceivedLocalNotification(notification)
    }

    return true
}

func application(_ application: UIApplication, didReceive notification: UILocalNotification) {
    Blesh.sharedInstance().bleshReceivedLocalNotification(notification)
}

func application(_ application: UIApplication, handleActionWithIdentifier identifier: String?, for notification: UILocalNotification, completionHandler: @escaping () -> Void) {
    Blesh.sharedInstance().bleshReceivedLocalNotification(notification)
}
```

</details>

<details> <summary> Objective-C </summary> <br>

```objc
#import <BleshSDK/Blesh.h>

-(BOOL) application: (UIApplication*)application
         didFinishLaunchingWithOptions: (NSDictionary*)launchOptions
{

    UILocalNotification* notification =[launchOptions
    objectForKey:UIApplicationLaunchOptionsLocalNotificationKey];

    if(notification){
        [[Blesh sharedInstance] bleshReceivedLocalNotification:notification];
    }
    return YES;
}

-(void) application: (UIApplication*)application
         didReceiveLocalNotification: (UILocalNotification*)notification {
    [[Blesh sharedInstance] bleshReceivedLocalNotification:notification];
}

-(void) application: (UIApplication*)application
         handleActionWithIdentifier: (NSString*)identifier
               forLocalNotification: (UILocalNotification*)notification
                  completionHandler: (void(^)())completionHandler{

    [[Blesh sharedInstance] bleshReceivedLocalNotification:notification];
    completionHandler();
}
```

</details>

</details>
</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.5 User Interactions </summary> <br>

BleshSDK provides the information that customer clicked on the notification. Once the user receives the push notification and opens it; BleshSDK informs your app that the user has interacted with your content. In order to receive this information, implement the code block below to your app inside any called function.

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Swift </summary><br>

```swift
Blesh.sharedInstance().didUserInteractWithCampaignView = { actionType, actionValue, actionFeedbackValue in

}
```

</details>
<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Objective-C </summary><br>

```objc
[[Blesh sharedInstance] setDidUserInteractWithCampaignView:^(NSString * actionType, NSString * actionValue, NSString * actionFeedbackValue) {

 }];
```

</details>
</details>
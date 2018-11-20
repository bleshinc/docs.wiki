## 1. Download BleshSDK

Suggested way to download and integrate BleshSDK is using Cocoapods.

<details> <summary>  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1.1 Cocoapods Integration </summary> <br>

In order to download BleshSDK using Cocoapods, just add the following line into your podfile.

```
pod 'BleshSDK', :git => 'https://github.com/bleshcom/BleshSDKPod.git', :branch => 'IDFA'
```
Then, run the following command in your terminal:

```
pod install
```


#### *If your application publish ads you must enable idfa on appstore connect, please use below command:

The BleshSDK collects the iOS Limit Ad Tracking ("advertisingTrackingEnabled") flag when collecting IDFA. BleshSDK fully complies with Apple requirement: “Check the value of this property before performing any advertising tracking. If the value is NO, use the advertising identifier only for the following purposes: frequency capping, conversion events, estimating the number of unique users, security and fraud detection, and debugging.”
BleshSDK uses IDFA only for: “conversion events, estimating the number of unique users”.
Please note that if your application uses **IDFA**, AdSupport.framework also needs to be imported.

## If your application don't want to collects idfa, please use below command:

```
pod 'BleshSDK', :git => 'https://github.com/bleshcom/BleshSDKPod.git', :branch => 'master'
```

**After installing a pod, please make sure to open your project using .xcworkspace extension.
</details>


<details> <summary>  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  1.2 Manual Integration </summary> <br>

You can download BleshSDK.framework from the address below.

#### *If your application publish ads you must enable idfa on appstore connect, please use below command:

```
https://github.com/bleshcom/BleshSDKPod/tree/IDFA
```

The BleshSDK collects the iOS Limit Ad Tracking ("advertisingTrackingEnabled") flag when collecting IDFA. BleshSDK fully complies with Apple requirement: “Check the value of this property before performing any advertising tracking. If the value is NO, use the advertising identifier only for the following purposes: frequency capping, conversion events, estimating the number of unique users, security and fraud detection, and debugging.”
BleshSDK uses IDFA only for: “conversion events, estimating the number of unique users”.

Please note that if your application uses **IDFA**, AdSupport.framework also needs to be imported.

## If your application don't want to collects idfa, please use the below link:

```
https://github.com/bleshcom/BleshSDKPod
```

Import BleshSDK.framework in your Xcode project. A sample screen shot is given below.

![](http://www.blesh.com/wp-content/uploads/2016/08/BleshSDKframework.png)

</details>
<br>

## 2. Import BleshSDK

For using BleshSDK on your project you must import BleshSDK your project and **also yo need to import those required frameworks to your project, as well.**


<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2.1 Import BleshSDK </summary>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Swift </summary> <br>

For this step you need to have Bridging Header file, If you don't have it, Create new Bridging header. And add below code. <br>

```objc
#import <BleshSDK/Blesh.h>
```

<img src="https://github.com/bleshinc/docs/blob/master/gifs/swiftBridgingHeader.gif"/><br>


</details>
<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Objective-C </summary> <br>

You can import BleshSDK any class on project.

```objc
#import <BleshSDK/Blesh.h>
```

</details>
</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2.2 Other Frameworks </summary> <br>

Accelerate.framework, AudioToolBox.framework, CoreLocation.framework, CoreBluetooth.framework, CoreTelephony.framework, SystemConfiguration.framework and UserNotifications.framework.

Please note that if your application publish ads you must enable idfa on appstore connect and also add AdSupport.framework to your project.

Find the reference image below.

![](http://www.blesh.com/wp-content/uploads/2016/08/others.png)

</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2.3 Blesh Notification Sound </summary> <br>

Include [BleshNotification.caf](https://www.dropbox.com/s/uex2pnkhgyid02e/BleshNotification.caf?dl=0) in your resources. It will appear as below.

![](http://www.blesh.com/wp-content/uploads/2016/08/sound.png)<br>
</details>

## 3. Permissions

To provide best UX for your users you need to have some permissions after your application is installed. Per iOS User guides apps can ask for required permissions with their own sentences. These configurations can be tuned under Info.plist folder.

You can, of course, get more privileges, but NSLocationAlwaysUsage permission is required for best iBeacon UX. If, either you don’t get or subscriber does not give this permission, your app does not get notified when the app is in background or not in working state.


<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.1 Location Permission </summary> <br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Our SDK uses iBeacon protocol which protocol needs location permission. For this reason we need to take that permission.

</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2 Notification Permission </summary> <br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; As you know we send a push notification for campaigns for this reason we need to take notification permission.

</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.3 Photo Add Permission </summary> <br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Our campaigns have a ability to take screenshot for current campaigns when users click to the save this campaign we take a screenshot and save it to gallery. for this reason we need to take photo add permission.

</details>

## 4. Configure Info.plist

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4.1 Credentials </summary> <br>

This step needs for initializing the BleshSDK in your project once the user credentials are received. If you do not have an appKey please send a mail to [sdk[at]blesh.com](mailto:sdk@blesh.com) .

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


To provide best UX for your users you need to have some permissions after your application is installed. Per iOS User guides apps can ask for required permissions with their own sentences. These configurations can be tuned under Info.plist folder.

You can, of course, get more privileges, but NSLocationAlwaysUsage permission is required for best iBeacon UX. If, either you don’t get or subscriber does not give this permission, your app does not get notified when the app is in background or not in working state.

**Info.plist**

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4.2.1 Location Permission </summary> <br>

#### Location Always And When In Use Usage Description

This is location always and when in use usage permission description. You need to give description for this permission if you any doubt about this description please contact us. Also you can use below text.

Text: “Your app requires this permission for serving with the best results”


```
<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string><# insert always and when in use usage description text #></string>
```

#### Location When In Use UsageDescription

This is location when in use usage permission description. You need to add description for this permission if you any doubt about this description please contact us. Also you can use below text.

Text: “Selecting this option causes a limited experience!”

```
<key>NSLocationWhenInUseUsageDescription</key>
<string><# insert when in use usage description text #></string>
```

#### Location Always Usage Description

This is location always usage permission description. You need to add description for this permission if you any doubt about this description please contact us. Also you can use below text.

Text: “Your app requires this permission for serving with the best results”

```
    <key>NSLocationAlwaysUsageDescription</key>
    <string><# insert always usage description text #></string>
```

**You can add permissions like above or you can copy & paste the following text to your info.plist file.**

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4.2.1.1 Code </summary><br>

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

This is photo usage or add usage permission description. We take screenshot on campaigns when user select the save this campaign. For this reason you need to add description for this permission if you any doubt about this description please contact us. Also you can use below text.

Text: “Your app requires this permission for taking screenshot of campaigns”

```
    <key>NSPhotoLibraryUsageDescription</key>
    <string><# insert photo library usage description #></string>
    <key> NSPhotoLibraryAddUsageDescription </key>
    <string><# insert photo add usage description text #></string>
```

</details><br>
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

Integration id and optional key are optional. IntegrationId field is for the unique subscriber token. You can give any information which makes the subscriber unique in your application’s understanding. Optional Key parameters are supplementary parameters reserved for future reference.

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Swift</summary><br>

```swift
// with Integration Id and Optional Key
Blesh.sharedInstance().integrationId("BleshIntegrationId").optionalKey("BleshOptinalKey").initBlesh()
```

```swift
// with one of them
Blesh.sharedInstance().integrationId("BleshIntegrationId").initBlesh()
```

```swift
// none of them
Blesh.sharedInstance().initBlesh()
```

</details>

<details><summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Objective-C</summary><br>

```objc
// with Integration Id and Optional Key
[[[[Blesh sharedInstance] integrationId: @"BleshIntegrationId"] optionalKey: @"BleshOptinalKey"] initBlesh];
```

```objc
// with one of them
[[[Blesh sharedInstance] integrationId: @"BleshIntegrationId"] initBlesh];
```

```objc
// none of them
[[Blesh sharedInstance] initBlesh];

```

</details><br>

</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.2 Notification </summary>

**BleshSDK needs to be notified about incoming notification interactions.**

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.2.1 Local Notifications </summary><br>

The following must be implemented on below methods:

```swift

func userNotificationCenter(_ center: UNUserNotificationCenter, didReceive response: UNNotificationResponse, withCompletionHandler completionHandler: @escaping () -> Void)

func userNotificationCenter(_ center: UNUserNotificationCenter, willPresent notification: UNNotification, withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void)

```

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Swift </summary> <br>

```swift
@available(iOS 10.0, *)
func userNotificationCenter(_ center: UNUserNotificationCenter, didReceive response: UNNotificationResponse, withCompletionHandler completionHandler: @escaping () -> Void) {
    Blesh.sharedInstance().bleshReceivedUNNotification(response.notification)
    completionHandler()
}
@available(iOS 10.0, *)
func userNotificationCenter(_ center: UNUserNotificationCenter, willPresent notification: UNNotification, withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void) {
    Blesh.sharedInstance().bleshReceivedUNNotification(notification)
    completionHandler([.alert,.sound])
}
```

</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Objective-C </summary> <br>

```objc

//Called when a notification is delivered when in background or closed
- (void)userNotificationCenter:(UNUserNotificationCenter *)center didReceiveNotificationResponse:(UNNotificationResponse *)response withCompletionHandler:(void (^)())completionHandler{

    [[Blesh sharedInstance] bleshReceivedUNNotification:response.notification];

    completionHandler();

}

//Called when a notification is delivered to a foreground app.
- (void)userNotificationCenter:(UNUserNotificationCenter *)center willPresentNotification:(UNNotification *)notification withCompletionHandler:(void (^)(UNNotificationPresentationOptions))completionHandler {

    [[Blesh sharedInstance] bleshReceivedUNNotification:notification];

    completionHandler(UNNotificationPresentationOptionAlert|UNNotificationPresentationOptionSound);
}

```
</details><br>


</details>

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.2.2 Remote Notifications </summary><br>

If we do agree on sending remote push you must implement this methods. If we do not agree please skip this part.

The following must be implemented for receiving remote notification on below methods:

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

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.2.2.1 Device Token </summary><br>

The following method must be implemented on didRegisterForRemoteNotificationsWithDeviceToken for BleshSDK notify about device Token:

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

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.2.3 Backward Compatibility </summary> <br>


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

<details> <summary> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.3 User Interactions </summary> <br>

Blesh SDK gives the information that customer clicked on the notification. Once the user receives the push notification and opens it; BleshSDK informs your app that the user has interacted with your content. In order to receive this information, implement the code block below to your app inside any called function.

<details><summary> Swift </summary><br>

```swift
Blesh.sharedInstance().didUserInteractWithCampaignView = { actionType, actionValue, actionFeedbackValue in

}
```

</details>
<details><summary> Objective-C </summary><br>

```objc
[[Blesh sharedInstance] setDidUserInteractWithCampaignView:^(NSString * actionType, NSString * actionValue, NSString * actionFeedbackValue) {

 }];
```

</details>
</details>

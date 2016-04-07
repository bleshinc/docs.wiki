Checklist;
- Implement a custom BroadcastReceiver
- Declare intent-filter in your manifest
- Cleanup previous declarations(if any) for local broadcasts from Blesh.

Blesh service should be started as usual;
```java
public void startBlesh(String apiUser, String apiKey, String phone_number) {
    startService(new BleshIntent.Builder(apiUser, apiKey, phone_number).optionalKey("M").getIntent(this));
}
```

* You may now remove all the previous declarations related to local broadcasts from Blesh. The above starting method is all you need to have inside the host application.
  
### Implement a custom BroadcastReceiver

```java
public class BleshTemplateResultReceiver extends BroadcastReceiver {
    private static final String TAG = "BleshTemplate";

    @Override
    public void onReceive(Context context, Intent intent) {
        if (intent.getAction().equals(BleshConstant.BLESH_TEMPLATE_RESULT_ACTION)) {
            Log.w(TAG, "received action type:" + intent.getStringExtra(BleshConstant.BLESH_ACTION_TYPE));
            Log.w(TAG, "received action value:" + intent.getStringExtra(BleshConstant.BLESH_ACTION_VALUE));
            
            // TODO - Your custom action here
        }
    }
}
```

### Declare intent-filter in your manifest

Instead of using LocalBroadcastManager, now you should register the above receiver in your ApplicationManifest.xml. This way, BleshTemplateResultReceiver will be triggered even when your host app is not running.

````xml
<receiver
    android:name=".BleshTemplateResultReceiver"
    android:enabled="true"
    android:exported="true" >
    <intent-filter>
        <action android:name="com.blesh.sdk.templateresultaction" />
    </intent-filter>
</receiver>
```

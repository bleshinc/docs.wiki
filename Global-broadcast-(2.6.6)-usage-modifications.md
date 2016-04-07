Implement the custom BroadcastReceiver below, with the corresponding action;

```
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

Instead of using LocalBroadcastManager, now you should register the above receiver in your ApplicationManifest.xml. This way, BleshTemplateResultReceiver will be triggered even when your host app is not running.

````
<receiver
    android:name=".BleshTemplateResultReceiver"
    android:enabled="true"
    android:exported="true" >
    <intent-filter>
        <action android:name="com.blesh.sdk.templateresultaction" />
    </intent-filter>
</receiver>
```

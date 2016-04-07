# Android-SDK
Android iBeacon SDK

### Changelog
#### 2.6.6
- Localbrodcast is replaced with a global one, now BleshTemplateResult is always delivered whether the host application is running or not

#### 2.6.3
- Init control fixed (ad-Id and timer control now works together, instead of overriding each other)

#### 2.6.0
- 6.0 runtime permission checks added
- IMEI and carrier parameters will be sent as "UNKNOWN" if the user revokes READ_PHONE_STATE permission
- BLE scan won't work without GPS enabled

#### 2.5.0
- Geofencing capability added
- ACCESS_FINE_LOCATION permission is required for geofencing

#### 2.0.0
- Silent Push capability added

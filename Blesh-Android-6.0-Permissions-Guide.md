Since Marshmallow(6.0), [dangerous permissions](http://developer.android.com/guide/topics/security/permissions.html#normal-dangerous) must be [requested at runtime](http://developer.android.com/training/permissions/requesting.html) from the user, using an Activity context.

For Blesh Android SDK, this means if you want to support devices running Android API level 23 and above(6.0) or if your project is compiled with ```targetApiLevel=23```, we are expecting you to request ACCESS_COARSE_LOCATION permission from your users at runtime for Blesh service to run properly.

####Why do we need location permission at all?



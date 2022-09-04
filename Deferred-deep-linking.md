Deep linking allows users to reach app content by clicking a link. This can be achieved even if the app is not installed.

## Setup in Mobile Marketing UI

Select your app, expand 'Deferred Deep Linking', then click 'Configuration' to start.

Enter the subdomain (of the lnk.click domain) that you want to use for your Deferred Deep Links.

To use Deferred Deep Links with your Android app, toggle the switch next to Android Config on. Enter the URL to your app in the Play Store, the Package for your app and the colon separated, SHA256 signing certificate fingerprint(s).

> Note that if you are publishing to Google Play and app signing by Google Play is enabled, you need to add two SHA256 fingerprints: one obtained from signing APK locally and one obtained from Google Play console. Fingerprints are necessary for deep linking into your app without showing a disambiguation dialog.

## Project setup

As mentioned in the initialization section deferred deep linking is configured during initialization.

Your optimove.json file should look something like this:
```json
{
  "optimoveCredentials": "YOUR_OPTIMOVE_CREDENTIALS",
  "optimobileCredentials": "YOUR_OPTIMOVE_MOBILE_CREDENTIALS",
  "inAppConsentStrategy": "in-app-disabled|auto-enroll|explicit-by-user",
  "enableDeferredDeepLinking": "false"
}
```

To integrate deep linking into your Android project, you have to complete the following steps.

Set the value of enableDeferredDeepLinking in the optimove.json to 'true'.
> Note that the value of enableDeferredDeepLinking should be a String.

Add an intent filter to your main activity:

```xml
<intent-filter android:label="deepLabel" android:autoVerify="true">
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <!-- Specify which URIs should be matched. Note, domain should be .lnk.click -->
    <data android:scheme="https" android:host="subdomain.lnk.click"/>
</intent-filter>
```

> Note that the subdomain you specify above should match the one you specified on the deep link configuration page on the Mobile Marketing UI.

> Note that setting `android:autoVerify="true"` will verify ownership of the domain, so, instead of offering a list of apps to select from your app will open automatically. No further actions are needed to enable this.

Add following overrides to the main activity:

```java
  @Override
    public void onCreate(Bundle savedInstanceState)
    {
        super.onCreate(savedInstanceState);
        Optimove.getInstance().seeIntent(getIntent(), savedInstanceState);
        // enable Cordova apps to be started in the background
        Bundle extras = getIntent().getExtras();
        if (extras != null && extras.getBoolean("cdvStartInBackground", false)) {
            moveTaskToBack(true);
        }

        // Set by <content src="index.html" /> in config.xml
        loadUrl(launchUrl);
    }
    @Override
    public void onWindowFocusChanged(boolean hasFocus) {
        super.onWindowFocusChanged(hasFocus);
        Optimove.getInstance().seeInputFocus(hasFocus);
    }

/*
 * If the main activity in AndroidManifest has android:launchMode="singleTop", add following lines as well.
 * It is advisable to have launch mode single top, as otherwise app link will create another copy of the
 * activity on top of the stack if activity is already running.
 */

//@Override
//protected void onNewIntent(Intent intent) {
//    super.onNewIntent(intent);
//    Optimove.getInstance().seeIntent(intent);
//}
```

Configure a deep link handler on the javascript side:
```javascript 
function deepLinkHandler(deepLinkObject){
   // deep link handling
  }
Optimove.setDeepLinkHandler(deepLinkData);
```

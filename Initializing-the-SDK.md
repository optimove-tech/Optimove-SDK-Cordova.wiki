Initialization

Depending on which features were enabled for your app you will be able to retreive the following credentials from your Mobile Marketing UI:

- **YOUR_OPTIMOVE_CREDENTIALS** – Your unique SDK token in order to identify your Optimove tenant
- **YOUR_OPTIMOVE_MOBILE_CREDENTIALS** – The mobile config used to identify your app bundle

Create a `optimove.json` file in your project's root directory with the following:

```json
{
  "optimoveCredentials": "YOUR_OPTIMOVE_CREDENTIALS",
  "optimobileCredentials": "YOUR_OPTIMOVE_MOBILE_CREDENTIALS",
  "inAppConsentStrategy": "in-app-disabled|auto-enroll|explicit-by-user",
  "enableDeferredDeepLinking": false
}
```

In your JS code, you can now use Optimove features

(Optional) Optimove SDK includes Firebase Bill of Materials. You may override BoM version by adding build-extras.gradle to platforms/android/app with the following content.
```
ext {
    // Optimove supports [19.0.0, 22.99.99] Firebase Messaging version range,
    // which corresponds to [20.0.0, 28.99.99] Bill of Materials version range.
    OptimoveFirebaseBoMVersion = "28.2.0"
}
```

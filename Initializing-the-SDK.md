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

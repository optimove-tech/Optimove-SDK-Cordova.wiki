### Changing the Push Icon

In order to change the push icon to a custom one, you need to add the following lines to your Cordova's `config.xml` file:

```xml
<config-file target="app/src/main/AndroidManifest.xml" parent="/manifest/application">
    <meta-data
        android:name="com.optimove.android.cordova.OptimoveInitProvider.notification_icon"
        android:resource="@drawable/notification" />
</config-file>
```

> Note that the icon must be a drawable resource, and not a mipmap resource.
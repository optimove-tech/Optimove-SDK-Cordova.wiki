### Changing the Push Icon (only for Android)

In order to change the push icon, you need to follow this guide.

1. #### Add the icon to your project

    Add the icon to your Android project's `res/drawable` folder.

    > Make sure to comply with the [status bar icon guidelines](https://developer.android.com/guide/practices/ui_guidelines/icon_design_status_bar.html) so the icon renders correctly on all devices. For help preparing assets, we suggest checking out the [Android Asset Studio](https://romannurik.github.io/AndroidAssetStudio/index.html)

2. #### Add the icon to your `config.xml` file

    ```xml
    <config-file target="app/src/main/AndroidManifest.xml" parent="/manifest/application">
        <meta-data
            android:name="com.optimove.android.cordova.OptimoveInitProvider.notification_icon"
            android:resource="@drawable/notification" />
    </config-file>
    ```

> Note that the icon must be a drawable resource, and not a mipmap resource.

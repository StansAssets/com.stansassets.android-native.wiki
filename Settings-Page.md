You may open device setting application pages by using a combination of [Intent](https://github.com/StansAssets/com.stansassets.android-native/wiki/Intent) & [**SA.Android.Provider.AN_Settings**](https://api.stansassets.com/android-native/SA.Android.Provider.AN_Settings.html) see the example below:
```csharp
    using SA.Android.App;
    using SA.Android.Content;
    using AN_Settings = SA.Android.Provider.AN_Settings;
    ...

    var intent = new AN_Intent(AN_Settings.ACTION_SETTINGS);
    AN_MainActivity.Instance.StartActivity(intent);
```
Feel free to explore another [**AN_Settings**](https://api.stansassets.com/android-native/SA.Android.Provider.AN_Settings.html) provider actions.

The [**SA.Android.Provider.AN_Settings**](https://api.stansassets.com/android-native/SA.Android.Provider.AN_Settings.html) class is designed as a reflection of Android [android.provider.Settings](https://developer.android.com/reference/android/provider/Settings)

The same way you can also lunch let's say a gallery app:
```csharp
    var intent = new AN_Intent();  
    intent.SetAction(AN_Intent.ACTION_VIEW);  
    intent.SetType("image/*");
    intent.AddFlags(AN_Intent.FLAG_ACTIVITY_NEW_TASK);
    AN_MainActivity.Instance.StartActivity(intent);
```
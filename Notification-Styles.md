A basic notification usually includes a title, a line of text, and one or more actions the user can perform in response. To provide even more information, you can also create large, expandable notifications by applying one of several notification templates as described on this page.

## Add a large image

To add an image in your notification, pass an instance of [**AN_NotificationCompat.BigPictureStyle**](https://api.stansassets.com/android-native/SA.Android.App.AN_NotificationCompat.BigPictureStyle.html) to [**SetStyle**()](https://api.stansassets.com/android-native/SA.Android.App.AN_NotificationCompat.Builder.html#SA_Android_App_AN_NotificationCompat_Builder_SetStyle_SA_Android_App_AN_NotificationCompat_Style_).
```csharp
    using SA.Android.App;
    using SA.Android.SupportV4.App;
    ...

    var builder = new AN_NotificationCompat.Builder();
    builder.SetContentText("BigPictureStyle");
    builder.SetContentTitle("BigPictureStyle title");
    var bigPictureStyle = new AN_NotificationCompat.BigPictureStyle();

    Texture2D bigPicture = GetBigPicture();
    Texture2D largeIcon = BigLargeIcon();

    bigPictureStyle.BigPicture(bigPicture);
    bigPictureStyle.BigLargeIcon(largeIcon);
    builder.SetStyle(bigPictureStyle);
    builder.SetDefaults(AN_Notification.DEFAULT_ALL);
```
## Add a large block of text

Apply [**AN_NotificationCompat.BigTextStyle**](https://api.stansassets.com/android-native/SA.Android.App.AN_NotificationCompat.BigTextStyle.html) to display text in the expanded content area of the notification:
```csharp
    using SA.Android.App;
    using SA.Android.SupportV4.App;

    ...
    var builder = new AN_NotificationCompat.Builder();
    builder.SetContentText("BigTextStyle");
    builder.SetContentTitle("BigTextStyle Title");

    var bigTextStyle = new AN_NotificationCompat.BigTextStyle();
    bigTextStyle.BigText("This is test big text style");
    builder.SetStyle(bigTextStyle);
    builder.SetDefaults(AN_Notification.DEFAULT_ALL);
```
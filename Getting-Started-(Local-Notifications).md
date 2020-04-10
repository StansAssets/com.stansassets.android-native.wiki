Local notifications are a way to inform users when new data becomes available for your app, even when your app is not running in the foreground. For example, a city builder game may inform a user that construction is complete, and a calendar app might inform the user of an upcoming appointment.

Unfortunately Android does not provide any functionality to cover this feature. So there are no "local notifications" on the Android platform. But they provide a variety of different ways how to [build and display the notifications](https://developer.android.com/guide/topics/ui/notifiers/notifications). So the developer had to handle the scheduling and delivery of its own. So we decided to implement the delivery system similar to [iOS local notifications](https://github.com/StansAssets/com.stansassets.android-native/wiki/Scheduling-Notifications) with TimeInterval Trigger.

### Enable Local Notifications API

When you are ready to add local notifications to your application, activate the Local Notifications support, under the [Android Native Editor](https://github.com/StansAssets/com.stansassets.android-native/wiki/How-to-use-Android-Native-Pro) window.

Click on the Local Notification service:

![GettingStarted(Local Notifications)](https://user-images.githubusercontent.com/63166821/78923015-34f44080-7aa0-11ea-8997-5abefc0b2544.jpg)

And make sure it's enabled:

![GettingStarted(Local Notifications)2](https://user-images.githubusercontent.com/63166821/78923012-33c31380-7aa0-11ea-9ca7-f46776751813.jpg)
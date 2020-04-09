Local notifications are a way to inform users when new data becomes available for your app, even when your app is not running in the foreground. For example, a city builder game may inform a user that construction is complete, and a calendar app might inform the user of an upcoming appointment.

Unfortunately Android does not provide any functionality to cover this feature. So there are no "local notifications" on the Android platform. But they provide a variety of different ways how to [build and display the notifications](https://unionassets.com/redirect?url=https%3A%2F%2Fdeveloper.android.com%2Fguide%2Ftopics%2Fui%2Fnotifiers%2Fnotifications). So the developer had to handle the scheduling and delivery of its own. So we decided to implement the delivery system similar to [iOS local notifications](https://unionassets.com/ios-native-pro/scheduling-notifications-633) with TimeInterval Trigger.

### Enable Local Notifications API

When you are ready to add local notifications to your application, activate the Local Notifications support, under the [Android Native Editor](https://unionassets.com/android-native-pro/how-to-use-android-native-pro-666) window.

Click on the Local Notification service:

![GettingStarted(Local Notifications)](https://user-images.githubusercontent.com/63166821/78923015-34f44080-7aa0-11ea-8997-5abefc0b2544.jpg)

And make sure it's enabled:

![GettingStarted(Local Notifications)2](https://user-images.githubusercontent.com/63166821/78923012-33c31380-7aa0-11ea-9ca7-f46776751813.jpg)
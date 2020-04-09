#### Before you begin

Before you can use the [Firebase Cloud Messaging](/redirect?url=https%3A%2F%2Ffirebase.google.com%2Fdocs%2Freference%2Funity%2Fclass%2Ffirebase%2Fmessaging%2Ffirebase-messaging), you will need to create a Firebase project, and add the Firebase Unity SDK packages to your Unity project. To use the API, you must first [configure your game](https://unionassets.com/redirect?url=https%3A%2F%2Fdevelopers.google.com%2Fgames%2Fservices%2Fconsole%2Fenabling) [](/redirect?url=https%3A%2F%2Ffirebase.google.com%2Fdocs%2Fcloud-messaging%2Funity%2Fclient%23set_up_your_app_in_the) in the Firebase console. Import [Firebase Unity SDK](/redirect?url=https%3A%2F%2Ffirebase.google.com%2Fdocs%2Fcloud-messaging%2Funity%2Fclient%23add_the_firebase_unity_sdk_to_your_app) to your project. You only need **FirebaseMessaging.package.** from the Firebase SDK.

#### Download resources

    Important: During the process, you must download a google-services.json file. 

You can [download this file](/redirect?url=https%3A%2F%2Fsupport.google.com%2Ffirebase%2Fanswer%2F7015592) again at any time.

#### API References

The Firebase Cloud Message library will be initialized when adding handlers for either the _TokenReceived_ or _MessageReceived_ events.Upon initialization, a registration token is requested for the client app instance. The app will receive the token with the _OnTokenReceived_ event, which should be cached for later use. You'll need this token if you want to target this specific device for messages.

The entire setup looks like this:
```csharp
    AN_FirebaseMessaging.Initialize((token) => {
        m_tokenText.text = token;
        AN_Logger.Log("FB Token: " + m_tokenText.text);
    });
```
In addition, you will need to register for the _OnMessageReceived_ event if you want to be able to receive incoming messages.
```csharp
    AN_FirebaseMessaging.OnFbMessageReceived.AddListener((message) => {
        AN_Logger.Log("msg.CollapseKey " + message.CollapseKey);
        AN_Logger.Log("msg.Error " + message.Error);
        AN_Logger.Log("msg.ErrorDescription " + message.ErrorDescription);
        AN_Logger.Log("msg.MessageId " + message.MessageId);
        AN_Logger.Log("msg.MessageType " + message.MessageType);
        AN_Logger.Log("msg.NotificationOpened " + message.NotificationOpened);
        AN_Logger.Log("msg.Priority " + message.Priority);
        AN_Logger.Log("msg.RawData " + message.RawData);
        AN_Logger.Log("msg.TO " + message.To);

        foreach (KeyValuePair<string, string> data in message.Data) {
            AN_Logger.Log("data key: " + data.Key + " data value: " + data.Value);
        }

        AN_Logger.Log("msg.link " + message.Link);
        AN_Logger.Log("msg.TimeToLive " + message.TimeToLive);

        if (message.Notification == null)
            return;

        AN_Logger.Log("msg.Notification.Title " + message.Notification.Title);
        AN_Logger.Log("msg.TitleLocalizationKey " + message.Notification.TitleLocalizationKey);
        AN_Logger.Log("msg.Body " + message.Notification.Body);

        m_messageText.text = message.Notification.Body;
    });
```
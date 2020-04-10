Achievements can be a great way to increase your users' engagement within your game. You can implement achievements in your game to encourage players to experiment with features they might not normally use, or to approach your game with entirely different play styles. Achievements can also be a fun way for players to compare their progress with each other and engage in light-hearted competition.

If you haven't already done so, you might find it helpful to review the [achievements game concepts](https://developers.google.com/games/services/common/concepts/achievements).

To start using the achievements API, your game must first obtain an [**AN_AchievementsClient**](https://api.stansassets.com/android-native/SA.Android.GMS.Games.AN_AchievementsClient.html) object. You can do this by calling the [**Games.GetAchievementClient()**](https://api.stansassets.com/android-native/SA.Android.GMS.Games.AN_Games.html#SA_Android_GMS_Games_AN_Games_GetAchievementsClient) method.

## Unlocking achievements

To unlock an achievement, call the [**AN_AchievementsClient.Unlock()**](https://api.stansassets.com/android-native/SA.Android.GMS.Games.AN_AchievementsClient.html#SA_Android_GMS_Games_AN_AchievementsClient_Unlock_System_String_) method and pass in the achievement ID. The following code snippet shows how your app can unlock achievements:
```csharp
    using SA.Android.GMS.Games;
    ...

    string achievementId = "YOUR_AchievementId_HERE";
    var client = AN_Games.GetAchievementsClient();
    client.Unlock(achievementId);
```
If the achievement is of the incremental type (that is, several steps are required to unlock it), call [**AN_AchievementsClient.Increment()**](https://api.stansassets.com/android-native/SA.Android.GMS.Games.AN_AchievementsClient.html#SA_Android_GMS_Games_AN_AchievementsClient_Increment_System_String_System_Int32_) instead. The following code snippet shows how your app can increment the player’s achievement:
```csharp
    using SA.Android.GMS.Games;
    ...

    int numSteps = 1;
    string achievementId = "YOUR_AchievementId_HERE";
    var client = AN_Games.GetAchievementsClient();
    client.Increment(achievementId, numSteps);
```
You do not need to write additional code to unlock the achievement; Google Play games services automatically unlocks the achievement once it reaches its required number of steps.

When making calls to update and load achievements, make sure to also follow these [best practices](https://developers.google.com/games/services/bestpractices) to avoid exceeding your API quota.

### Immediate Operations

As an alternative to the following methods:

*   Reveal
*   Unlock
*   Increment

You may use the Immediate analogs:

*   RevealImmediate
*   UnlockImmediate
*   IncrementImmediate

The main difference is that this form of the API will attempt to update the user's achievement on the server immediately. And you will be able to pass the callback that gets's called once the server has been updated. See the example bellow:
```csharp
    using SA.Android.GMS.Games;
    ...

    string achievementId = "YOUR_AchievementId_HERE";
    client.RevealImmediate(achievementId, (result) => {
        Debug.Log("Operation Succeeded: " + result.IsSucceeded);
    });
```
## Displaying achievements

To show a player's achievements, call [**AN_AchievementsClient.GetAchievementsIntent()**](https://api.stansassets.com/android-native/SA.Android.GMS.Games.AN_AchievementsClient.html#SA_Android_GMS_Games_AN_AchievementsClient_GetAchievementsIntent_Action_SA_Android_GMS_Games_AN_IntentResult__) to get an [**AN_Intent**](https://api.stansassets.com/android-native/SA.Android.Content.AN_Intent.html) to create the default achievements user interface. Your game can then bring up the UI by calling [**StartActivityForResult**](https://api.stansassets.com/android-native/SA.Android.App.AN_Activity.html#SA_Android_App_AN_Activity_StartActivityForResult_AN_Intent_Action_SA_Android_App_AN_ActivityResult__). The following code snippet shows how your app can display the default achievement user interface.
```csharp
    using SA.Android.App;
    using SA.Android.GMS.Games;
    ...

    var client = AN_Games.GetAchievementsClient();
    client.GetAchievementsIntent((result) => {
        if(result.IsSucceeded) {
            var intent = result.Intent;
            AN_ProxyActivity proxy = new AN_ProxyActivity();
            proxy.StartActivityForResult(intent, (intentResult) => {
                proxy.Finish();
                //TODO you might want to check is user had sigend out with that UI
            });

        } else {
            Debug.Log("Failed to Get Achievements Intent " + result.Error.FullMessage);
        }
    });
```
An example of the default achievements UI is shown below.

![Achievements](https://user-images.githubusercontent.com/63166821/78921095-0f196c80-7a9d-11ea-900a-f41a88675183.jpg)

### Creating In-Game achievements UI

If instead of using the default Google Play UI, you would like to build your own achievements in-game UI, you can load the achievements metadata. See the snippet below:
```csharp
    var client = AN_Games.GetAchievementsClient();
    client.Load(false, (result) => {       
        if (result.IsSucceeded) {
            AN_Logger.Log("Load Achievements Succeeded, count: " + result.Achievements.Count);
            foreach (var achievement in result.Achievements) {
                AN_Logger.Log("------------------------------------------------");
                AN_Logger.Log("achievement.AchievementId: " + achievement.AchievementId);
                AN_Logger.Log("achievement.Description: " + achievement.Description);
                AN_Logger.Log("achievement.Name: " + achievement.Name);
                AN_Logger.Log("achievement.UnlockedImageUri: " + achievement.UnlockedImageUri);
                AN_Logger.Log("achievement.CurrentSteps: " + achievement.CurrentSteps);
                AN_Logger.Log("achievement.TotalSteps: " + achievement.TotalSteps);
                AN_Logger.Log("achievement.Type: " + achievement.Type);
                AN_Logger.Log("achievement.State: " + achievement.State);
            }

            AN_Logger.Log("------------------------------------------------");
        } else {
            Debug.Log("Load Achievements Failed: " + result.Error.FullMessage);
        }
     });
```
#### AchievementState
```csharp
    public enum AchievementState 
    {
        UNLOCKED = 0,
        REVEALED = 1,
        HIDDEN = 2,
    }
```
#### AchievementType
```csharp
    public enum AchievementType
    {
        STANDARD = 0,
        INCREMENTAL = 1,
    }
```
As you may notice the [**AN_Achievement**](https://api.stansassets.com/android-native/SA.Android.GMS.Games.AN_Achievement.html) object contains [**UnlockedImageUri**](https://api.stansassets.com/android-native/SA.Android.GMS.Games.AN_Achievement.html#SA_Android_GMS_Games_AN_Achievement_UnlockedImageUri) property. The URL will be formatted similarly to the example below:

    content://com.google.android.gms.games.background/images/b4d1b8fd/2956

This means you can't use [UnityWebRequest](https://docs.unity3d.com/ScriptReference/Networking.UnityWebRequest.html) to download the image using this URL. Since google play stores all the images locally. In order to obtain an image that you can use in your game, you need to use [Image Manager](https://github.com/StansAssets/com.stansassets.android-native/wiki/Image-Manager#load-an-image-by-url).
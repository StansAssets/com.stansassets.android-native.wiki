The [`AN_MediaPlayer`](https://api.stansassets.com/android-native/SA.Android.Media.AN_MediaPlayer.html) class can be used to control the playback of audio/video files and streams.

Make sure Media Player API state is **Enabled** before you use it.

![MediaPlayer](https://user-images.githubusercontent.com/63166821/78918324-eb542780-7a98-11ea-92a2-ea7db85f4bf1.jpg)

### Play Remove Video

The [ShowRemoteVideo](https://api.stansassets.com/android-native/SA.Android.Media.AN_MediaPlayer.html#SA_Android_Media_AN_MediaPlayer_ShowRemoteVideo_System_String_Action_) method will open full-screen video player and will automatically play the video by a given URL. See the snippet below:
```csharp
    using SA.Android.Media;
    ...

    var movieURL = "https://videocdn.bodybuilding.com/video/mp4/62000/62792m.mp4";
    AN_MediaPlayer.ShowRemoteVideo(movieURL, () => {
        Debug.Log("Video closed");
    });
```
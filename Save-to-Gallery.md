You may save any Texture2D to the gallery. The only limitation, that texture has to be [readable](/redirect?url=https%3A%2F%2Fdocs.unity3d.com%2FScriptReference%2FTextureImporter-isReadable.html).

In the example below, I am going to use **SA_ScreenUtil.TakeScreenshot** in order to generate app screen screenshot and save it to the gallery. However, you may use any other way to get the picture you want to add into the user phone gallery.
```csharp
    using SA.Foundation.Utility;
    using SA.Android.Gallery;
    ...

    SA_ScreenUtil.TakeScreenshot((screenshot) => {
        AN_Gallery.SaveImageToGallery(screenshot, "Example Scnee", (result) => {
            if (result.IsFailed) {
                AN_Logger.Log("Filed:  " + result.Error.Message);
                return;
            }

            AN_Logger.Log("Screenshot has been saved to:  " + result.Path);
        });
    });
```
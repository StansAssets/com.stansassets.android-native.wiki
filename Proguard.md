When building with proguard, make sure you gave the following lines in your **proguard.txt:**
```csharp
    #Stan's Assets
    -keep class com.stansassets.** {*;}
    -dontwarn com.stansassets.**
```
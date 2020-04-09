Android Native gives you access to the native Android [PackageManager](/redirect?url=https%3A%2F%2Fdeveloper.android.com%2Freference%2Fandroid%2Fcontent%2Fpm%2FPackageManager) via **AN_PackageManager** class.

First of all, you need to get **AN_PackageManager** instance. See the example below:
```csharp
    using SA.Android.App;
    using SA.Android.Content.Pm;
    ...

    AN_PackageManager pm = AN_MainActivity.Instance.GetPackageManager();
```
Then you can retrieve information about any installed application, including your own. If you need to get the information about your own app, <span>simply</span> set a value of the packageName variable to your current application bundle name. See the example below:
```csharp
    using SA.Android.App;
    using SA.Android.Content.Pm;
    ...

    string packageName = "any.app.package.name";
    var pm = AN_MainActivity.Instance.GetPackageManager();
    AN_PackageInfo packageInfo =  pm.GetPackageInfo(packageName, 0);
    Debug.Log("packageInfo.VersionName: " + packageInfo.VersionName);
    Debug.Log("packageInfo.PackageName: " + packageInfo.PackageName);
    Debug.Log("packageInfo.SharedUserId: " + packageInfo.SharedUserId);
```
You can learn more about how the Package manager may be used with the [PackageManager Guide](https://unionassets.com/android-native-pro/packagemanager-707).
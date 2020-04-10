The [`AN_WheelPickerDialog`](https://api.stansassets.com/android-native/SA.Android.App.AN_WheelPickerDialog.html) is a simple dialog containing native `NumberPicker` for Android. This component allows your app user to pick any data from wheel picker that you want.
```csharp
    using SA.Android.App;
```
First al all you need to set data for our picker and then create a new instance of it:
```csharp
    var values = new List{"Test 1", "Test 2", "Test 3"};
    AN_WheelPickerDialog picker = new AN_WheelPickerDialog(m_Values);
```
Then just call [`Show()`](https://api.stansassets.com/android-native/SA.Android.App.AN_WheelPickerDialog.html#SA_Android_App_AN_WheelPickerDialog_Show_Action_SA_Android_App_AN_WheelPickerResult__) to show your picker:
```csharp
    picker.Show((pickerResult) =>
    {
        UM_WheelPickerResult result;
        if(pickerResult.IsSucceeded)
        {
            var pickerValue = pickerResult.Value;
            result = new UM_WheelPickerResult(pickerValue);
        }
        else
        {
            result = new UM_WheelPickerResult(pickerResult.Error);
        }
    });
```
It will be looking like this:

![WheelPickerDialog](https://user-images.githubusercontent.com/63166821/78918653-67e70600-7a99-11ea-91e6-72d2fbaa61f1.jpg)

Also, don't forget to check if you using Android platform as current build.
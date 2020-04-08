The [`ISN_UIWheelPickerController`](https://api.stansassets.com/ios-native/SA.iOS.UIKit.ISN_UIWheelPickerController.html) is a simple dialog containing native `UIPickerView` for iOS. This component allows your app user to pick any data from wheel picker that you want.
```csharp
    using SA.iOS.UIKit;
```
First al all you need to set data for our picker and then create a new instance of it:
```csharp
    var values = new List{"Test 1", "Test 2", "Test 3"};
    ISN_UIWheelPickerController pickerController = new ISN_UIWheelPickerController(values);
```
Then just call [`Show()`](https://api.stansassets.com/ios-native/SA.iOS.UIKit.ISN_UIWheelPickerController.html#SA_iOS_UIKit_ISN_UIWheelPickerController_Show_Action_SA_iOS_UIKit_ISN_UIWheelPickerResult__) to show your picker:
```csharp
    pickerController.Show((pickerResult) =>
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

![WheelPickerDialog](https://user-images.githubusercontent.com/63166821/78597280-e81d2980-7855-11ea-959f-fe4d4dfceb83.png)

Also, don't forget to check if you using iOS platform as current build.
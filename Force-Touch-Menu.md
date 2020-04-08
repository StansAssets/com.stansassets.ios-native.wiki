With iOS 3d touch you can add addition app launch options that will look similar to the ones on the screenshot below:

![ForceTouchMenu](https://user-images.githubusercontent.com/63166821/78603818-6d5a0b80-7861-11ea-9dc8-aeda5c630be2.png)


If you want to add and handle similar menu items for your app, you need to complete 2 simple steps:

1) Add menu items to your app using IOS Native settings:


<img width="442" alt="ForceTouchMenu1" src="https://user-images.githubusercontent.com/63166821/78603834-72b75600-7861-11ea-9e6d-6616f1d9e6fc.png">


2) Handle the menu items actions:

You can check if the application has been launched with shortcut item by checking [**GetAppOpenShortcutItem**](https://api.stansassets.com/ios-native/SA.iOS.UIKit.ISN_UIApplicationDelegate.html#SA_iOS_UIKit_ISN_UIApplicationDelegate_GetAppOpenShortcutItem) value. (if a value is empty, an application has been launched normally)
```csharp
    namespace SA.iOS.UIKit 
    ...
    var iteam = ISN_UIApplication.ApplicationDelegate.GetAppOpenShortcutItem();
    if(iteam != null) {
        Debug.Log(iteam.Type);
    }
```
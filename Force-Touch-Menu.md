With iOS 3d touch you can add addition app launch options that will look similar to the ones on the screenshot below:

![](https://d19oqafiwfkr0c.cloudfront.net/content-image/original-37a535c8-5af0bbaa7fb1c.jpg)

If you want to add and handle similar menu items for your app, you need to complete 2 simple steps:

1) Add menu items to your app using IOS Native settings:

![](https://d19oqafiwfkr0c.cloudfront.net/content-image/original-d50ba26b-5af0bc16139ac.png)

2) Handle the menu items actions:

You can check if the application has been launched with shortcut item by checking **GetAppOpenShortcutItem** value. (if a value is empty, an application has been launched normally)
```csharp
    namespace SA.iOS.UIKit 
    ...
    var iteam = ISN_UIApplication.ApplicationDelegate.GetAppOpenShortcutItem();
    if(iteam != null) {
        Debug.Log(iteam.Type);
    }
```
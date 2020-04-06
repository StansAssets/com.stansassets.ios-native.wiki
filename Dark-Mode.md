The following code snippet shows how you can define if the user set dark mode UI inside the iOS Settings app

![](https://d19oqafiwfkr0c.cloudfront.net/content-image/original-7f8b1e8b-5e112ae2ab39c.jpg)
```csharp
    using SA.iOS.UIKit;
    ...

    var userInterfaceStyle = ISN_UIScreen.MainScreen.TraitCollection.UserInterfaceStyle;
    if (userInterfaceStyle == ISN_UIUserInterfaceStyle.Dark)
    {
        // Use Dark Skin.
    }
    else
    {
        //use Light Skin.
    }
```
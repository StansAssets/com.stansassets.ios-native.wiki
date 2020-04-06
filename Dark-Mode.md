The following code snippet shows how you can define if the user set dark mode UI inside the iOS Settings app

![DarkMode](https://user-images.githubusercontent.com/63166821/78597609-814c4000-7856-11ea-8034-c25566569ca9.png)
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
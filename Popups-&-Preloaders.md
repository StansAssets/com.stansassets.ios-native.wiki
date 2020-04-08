Use the [ISN_UIAlertController](https://api.stansassets.com/ios-native/SA.iOS.UIKit.ISN_UIAlertController.html) class o configure alerts and action sheets with the message that you want to display and the actions from which to choose. After configuring the alert controller with the actions and style you want, present it using the [Present](https://api.stansassets.com/ios-native/SA.iOS.UIKit.ISN_UIAlertController.html#SA_iOS_UIKit_ISN_UIAlertController_Present) method. UIKit displays alerts and action sheets modally over your app's content. In addition to displaying a message to a user, you can associate actions with your alert controller to give the user a way to respond. For each action, you add using the [`addAction`](https://api.stansassets.com/ios-native/SA.iOS.UIKit.ISN_UIAlertController.html#SA_iOS_UIKit_ISN_UIAlertController_AddAction_SA_iOS_UIKit_ISN_UIAlertAction_) method, the alert controller configures a button with the action details. When the user taps that action, the alert controller executes the block you provided when creating the action object.

The code listing below shows how to configure and present a simple alert message:
```csharp
    using SA.iOS.UIKit;
    ...
    ISN_UIAlertController alert = new ISN_UIAlertController("My Alert", "This is an alert.", ISN_UIAlertControllerStyle.Alert);
    ISN_UIAlertAction defaultAction = new ISN_UIAlertAction("Ok", ISN_UIAlertActionStyle.Default, () => {
        //Do something
    });

    alert.AddAction(defaultAction);
    alert.Present();
```
You may also add an icon to the [**ISN_UIAlertAction**](https://api.stansassets.com/ios-native/SA.iOS.UIKit.ISN_UIAlertAction.html) using the [**SetImage**](https://api.stansassets.com/ios-native/SA.iOS.UIKit.ISN_UIAlertAction.html#SA_iOS_UIKit_ISN_UIAlertAction_SetImage_Texture2D_) method see the example below:
```csharp
    ISN_UIAlertController alert = new ISN_UIAlertController("My Alert", "granted", ISN_UIAlertControllerStyle.Alert);
    ISN_UIAlertAction defaultAction = new ISN_UIAlertAction("Ok", ISN_UIAlertActionStyle.Default, () => {
        //Do something
    });

    //Addint an icon.
    Texture2D icon = GetIcon();
    defaultAction.SetImage(icon);

    alert.AddAction(defaultAction);
    alert.Present();
```
Please note that the [**Texture2D**](https://api.stansassets.com/ios-native/SA.iOS.UIKit.ISN_UIAlertAction.html#SA_iOS_UIKit_ISN_UIAlertAction_SetImage_Texture2D_) you provide as an icon has to be [readable](https://docs.unity3d.com/ScriptReference/TextureImporter-isReadable.html). The code result will look similar to a screenshot below:

![Popups Preloaders](https://user-images.githubusercontent.com/63166821/78595673-206f3880-7853-11ea-8734-69a4e56b4876.png)


Next snippet show's hot to make a simple dialog:
```csharp
    using SA.iOS.UIKit;
    ...
    ISN_UIAlertController alert = new ISN_UIAlertController("Hello", "Would you like to continue.", ISN_UIAlertControllerStyle.Alert);
    ISN_UIAlertAction yesAction = new ISN_UIAlertAction("Yes", ISN_UIAlertActionStyle.Default, () => {
        //User said yes
    });

    //We can highlight button to show that 
    //this option is preffered to be choosen
    yesAction.MakePreffered();

    ISN_UIAlertAction noAction = new ISN_UIAlertAction("No", ISN_UIAlertActionStyle.Default, () => {
        //User said no
    });

    alert.AddAction(yesAction);
    alert.AddAction(noAction);
    alert.Present();
```
Feel free to also use different actions styles from [ISN_UIAlertActionStyle](https://api.stansassets.com/ios-native/SA.iOS.UIKit.ISN_UIAlertActionStyle.html) and alert styles [ISN_UIAlertControllerStyle](https://api.stansassets.com/ios-native/SA.iOS.UIKit.ISN_UIAlertControllerStyle.html).

If you are looking for popup similar to a picture below, take a look at [Store Review Controller](https://github.com/StansAssets/com.stansassets.ios-native/wiki/Store-Review-Controller).

<img width="250" alt="Popups Preloaders2" src="https://user-images.githubusercontent.com/63166821/78595687-2402bf80-7853-11ea-97ab-09e358d0b2c4.png">

## Preloader

There is a lot of situation during app execution logic when you want simply lock the screen with preloader, and have user wait until you finish some important operation. Like for example In-App transaction validations, or whatever else you have.

To lock the screen simply use:
```csharp
    using SA.iOS.UIKit;
    ...
    ISN_Preloader.LockScreen();
```
And when you need to unlock the screen and hide the preloader:
```csharp
    using SA.iOS.UIKit;
    ...
    ISN_Preloader.UnlockScreen();
```
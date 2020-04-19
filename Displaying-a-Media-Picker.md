Let users choose the music they want to play by displaying a media picker interface from within your app.

## Overview
Adding a media-picker view controller to your app allows users to choose music items from their Apple Music library without leaving your app. You can configure the media picker to accept single or multiple items from the user.

 
>**Importan:**
>Your app's Info.plist file must include the [NSAppleMusicUsageDescription](https://developer.apple.com/documentation/bundleresources/information_property_list/nsapplemusicusagedescription?language=objc) key prior to accessing the user's music library. If that key is not present, displaying the media picker will cause your app to exit.

## Adopt the Protocol and Create the System Music Player
To enable your app to respond to user input, adopt the [ISN_IMPMediaPickerControllerDelegate](https://api.stansassets.com/ios-native/SA.iOS.MediaPlayer.ISN_IMPMediaPickerControllerDelegate.html) protocol.

```csharp
class MyMediaPickerDelegate : ISN_IMPMediaPickerControllerDelegate
{
    ....
}
```

## Add the Media-Picker View Controller
Set the media-picker view controller as a popover presentation controller when you target an iPad. Set the source view and delegate, and present the media picker. In this example, the media picker allows the user to select multiple items.

```csharp
using SA.iOS.UIKit;
using SA.iOS.MediaPlayer;
...

var pickerController = new ISN_MPMediaPickerController();
pickerController.AllowsPickingMultipleItems = true;

if (ISN_UIDevice.CurrentDevice.UserInterfaceIdiom == ISN_UIUserInterfaceIdiom.IPad)
    pickerController.ModalPresentationStyle = ISN_UIModalPresentationStyle.Popover;

pickerController.SetDelegate(new MyMediaPickerDelegate());
pickerController.PresentViewController(true, () => {});
```
## Implement the Protocol Methods
Implement two methods from the [ISN_IMPMediaPickerControllerDelegate](https://api.stansassets.com/ios-native/SA.iOS.MediaPlayer.ISN_IMPMediaPickerControllerDelegate.html) protocol: [DidPickMediaItems](https://api.stansassets.com/ios-native/SA.iOS.MediaPlayer.ISN_IMPMediaPickerControllerDelegate.html#SA_iOS_MediaPlayer_ISN_IMPMediaPickerControllerDelegate_DidPickMediaItems_SA_iOS_MediaPlayer_ISN_MPMediaPickerController_SA_iOS_MediaPlayer_ISN_MPMediaItemCollection_) and [MediaPickerDidCancel](https://api.stansassets.com/ios-native/SA.iOS.MediaPlayer.ISN_IMPMediaPickerControllerDelegate.html#SA_iOS_MediaPlayer_ISN_IMPMediaPickerControllerDelegate_MediaPickerDidCancel_SA_iOS_MediaPlayer_ISN_MPMediaPickerController_). Inside these methods, add code to handle the user's choice of items to create a music queue, and code to [dismiss](https://api.stansassets.com/ios-native/SA.iOS.UIKit.ISN_UIViewController.html#SA_iOS_UIKit_ISN_UIViewController_Dismiss_System_Boolean_Action_) the view controller. The following code shows how to set the music player queue, begin playing the user's choices, and dismiss the view controller if the user doesn't choose any media items:

```csharp
class MyMediaPickerDelegate : ISN_IMPMediaPickerControllerDelegate
{
    public void DidPickMediaItems(ISN_MPMediaPickerController mediaPicker, ISN_MPMediaItemCollection mediaItemCollection)
    {
        var musicPlayer = ISN_MPMusicPlayerController.SystemMusicPlayer;
        musicPlayer.SetQueueWithItemCollection(mediaItemCollection);
        musicPlayer.Play();

        mediaPicker.Dismiss(true, () => { });
    }

    public void MediaPickerDidCancel(ISN_MPMediaPickerController mediaPicker)
    {
        mediaPicker.Dismiss(true, () => { });
    }
}
```

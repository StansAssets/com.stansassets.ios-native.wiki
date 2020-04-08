**Warnign:** Please note that iOS Camera view does not support landscape orientation. So if your application/game is locked to the landscaper mode, your application may crash when attempting to present camera view:

Terminating app due to uncaught exception 'UIApplicationInvalidInterfaceOrientation', reason: 'Supported orientations has no common orientation with the application, and [CAMViewfinderViewController shouldAutorotate] is returning YES'

The workaround is to allow all the orientations (or at least add one portrait option).

<img width="518" alt="PickCaptureanImage" src="https://user-images.githubusercontent.com/63166821/78596578-b3f53900-7854-11ea-8f32-71e63f64e3a8.png">

Then if you want your game to be locked in a landscape, you can lock orientation when the game starts:
```csharp
    using UnityEngine;
    ...

    creen.orientation = ScreenOrientation.LandscapeLeft;
```
Then before you about to present camera view, make sure you allow portrait orientation before showing the camera view.
```csharp
    using UnityEngine;
    ...

    Screen.orientation = ScreenOrientation.AutoRotation;
```
And once you are done with the camera, you can lock back to the landscape orientation.

### Image Capture Sample

The samples below show how to quickly configure [ISN_UIImagePickerController](https://api.stansassets.com/ios-native/SA.iOS.UIKit.ISN_UIImagePickerController.html) for common operations with an image.

### Pick an Image from Photo Library
```csharp
    using SA.iOS.UIKit;
    using SA.iOS.AVFoundation;
    ...

    ISN_UIImagePickerController picker = new ISN_UIImagePickerController();
    picker.SourceType = ISN_UIImagePickerControllerSourceType.Album;
    picker.MediaTypes = new List<string>() { ISN_UIMediaType.IMAGE};
    picker.MaxImageSize = 512;
    picker.ImageCompressionFormat = ISN_UIImageCompressionFormat.JPEG;
    picker.ImageCompressionRate = 0.8f;

    picker.Present((result) => {
        if (result.IsSucceeded) {
            Debug.Log("IMAGE local path: " + result.ImageURL);
            //Example how to assing thumbnail to Image m_image
            m_image.sprite = result.Image.ToSprite();
            //Example how to assing thumbnail to GameObject m_go;
            m_go.GetComponent<Renderer>().material.mainTexture = result.Image;
        } else {
            Debug.Log("Madia picker failed with reason: " + result.Error.Message);
        }
    });
```
### Capture an Image from Camera
```csharp
    ISN_UIImagePickerController picker = new ISN_UIImagePickerController();
    picker.SourceType = ISN_UIImagePickerControllerSourceType.Camera;
    picker.CameraDevice = ISN_UIImagePickerControllerCameraDevice.Rear;
    picker.MediaTypes = new List<string>() { ISN_UIMediaType.IMAGE};
    picker.MaxImageSize = 512;
    picker.ImageCompressionFormat = ISN_UIImageCompressionFormat.JPEG;
    picker.ImageCompressionRate = 0.8f;

    picker.Present((result) => {
        if (result.IsSucceeded) {
            Debug.Log("IMAGE local path: " + result.ImageURL);
            //Example how to assing thumbnail to Image m_image
            m_image.sprite = result.Image.ToSprite();
            //Example how to assing thumbnail to GameObject m_go;
            m_go.GetComponent<Renderer>().material.mainTexture = result.Image;
        } else {
            Debug.Log("Madia picker failed with reason: " + result.Error.Message);
        }
    });
```
### Additional Options

You can also define the [**ModalPresentationStyle**](https://api.stansassets.com/ios-native/SA.iOS.UIKit.ISN_UIImagePickerController.html#SA_iOS_UIKit_ISN_UIImagePickerController_ModalPresentationStyle) if you like:
```csharp
    ISN_UIImagePickerController picker = new ISN_UIImagePickerController();
    picker.ModalPresentationStyle = ISN_UIModalPresentationStyle.FullScreen;
```
You can check the available styles [here](https://developer.apple.com/documentation/uikit/uimodalpresentationstyle?language=objc)
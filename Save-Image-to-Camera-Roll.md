Saving any texture to the camera roll is fairly simple and can be accomplished with **ISN_PhotoAlbum** class. The example below adds the specified image to the user’s Camera Rol. When used on an iOS device without a camera, this method adds the image to the Saved Photos album rather than to the Camera Roll album.

```csharp
using SA.iOS.UIKit;
...
Texture2D myImage = GetImage();
ISN_PhotoAlbum.UIImageWriteToSavedPhotosAlbum(myImage, (result) => {
    if(result.IsSucceeded) 
        Debug.Log("Image saved");
    else 
        Debug.Log("Error: " + result.Error.Message);
});
```

Based on iOS [UIKit::UIImageWriteToSavedPhotosAlbum](https://developer.apple.com/documentation/uikit/1619125-uiimagewritetosavedphotosalbum?language=objc)   
There is also an ability to save a screenshot out of the box:

```csharp
using SA.iOS.UIKit;
...
ISN_PhotoAlbum.SaveScreenshotToCameraRoll((result) =&gt; {
    if (result.IsSucceeded) 
        Debug.Log("screenshot saved saved");
    else 
        Debug.Log("Error: " + result.Error.Message);
    
});
```
**Important:** Do not forget that you can use Photo Library related API, only after a user has authorized access to Photo Library for your app. If you try to use API without authorization, the system will ask for permission automatically. If a user allows Photo Library access, you good, otherwise, an operation will be failed, and you may not even receive a callback from the method. So it's in your best interest to request user authorization before you attempt to use a Photo Library. 

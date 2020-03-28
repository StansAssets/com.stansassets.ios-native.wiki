`UISaveVideoAtPathToSavedPhotosAlbum` will add a movie at the specified path to the user’s Camera Roll album.
Before calling this function, call the `UIVideoAtPathIsCompatibleWithSavedPhotosAlbum` function to determine if it is possible to save movies to the Camera Roll album. For a code example, refer to [Camera Programming Topics for iOS](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/CameraAndPhotoLib_TopicsForIOS/Introduction/Introduction.html#//apple_ref/doc/uid/TP40010400).

```csharp
using SA.iOS.UIKit;
...
string videoPath = GetMyVideoPath();
if (ISN_PhotoAlbum.UIVideoAtPathIsCompatibleWithSavedPhotosAlbum(videoPath))
{
    ISN_PhotoAlbum.UISaveVideoAtPathToSavedPhotosAlbum(videoPath, result =>
    {
        if (result.IsSucceeded)
            Debug.Log("Video saved.");
        else
            Debug.Log("Error: " + result.Error.Message);
    });
}
```

Based on iOS [UIKit::UISaveVideoAtPathToSavedPhotosAlbum](https://developer.apple.com/documentation/uikit/1619162-uisavevideoatpathtosavedphotosal?language=objc)
Before using any AVKIt API, make sure you followed the instructions in [Getting Started](https://unionassets.com/ios-native-pro/getting-started-with-avkit-665) article.

The [ISN_AVPlayerViewController](https://unionassets.com/ios-native-pro/api-reference-664#isn_avplayerviewcontroller) is an object that displays the video content from a player object along with system-supplied playback controls.

The following code snippet shows how you can play video using the web URL:
```csharp
    using SA.iOS.Foundation;
    using SA.iOS.AVFoundation;
    using SA.iOS.AVKit;
    ...

    var url = ISN_NSURL.URLWithString("https://clips.vorwaerts-gmbh.de/big_buck_bunny.mp4");
    var player = new ISN_AVPlayer(url);

    var viewController = new ISN_AVPlayerViewController();
    viewController.Player = player;

    //Optional setting that you can apply
    player.Volume = 0.8f;

    viewController.ShowsPlaybackControls = true;
    viewController.AllowsPictureInPicturePlayback = false;
    viewController.ShouldCloseWhenFinished = false;

    viewController.Show();
```
If you want to store some videos locally and it inside your application build. You can put it inside Unity [StreamingAssets](/redirect?url=https%3A%2F%2Fdocs.unity3d.com%2FManual%2FStreamingAssets.html)assets folder.

The example below demonstrates how you may play video from the root of your StreamingAssets folder:
```csharp
    var url = ISN_NSURL.StreamingAssetsURLWithPath("big_buck_bunny.mp4");
    var player = new ISN_AVPlayer(url);
    player.Volume = 0;

    var viewController = new ISN_AVPlayerViewController();
    viewController.Player = player;
    viewController.Show();
```
For more details and playing options, have a look at [ISN_AVPlayerViewController](https://unionassets.com/ios-native-pro/api-reference-664#isn_avplayerviewcontroller) and [ISN_AVPlayer](https://unionassets.com/ios-native-pro/api-reference-613#isn_avplayer) classes.
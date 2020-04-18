Before you begin, make sure that Media Plater service is enabled under the plugin [Settings](https://github.com/StansAssets/com.stansassets.ios-native/wiki/How-to-use-IOS-Native-Pro#manage-features).

<img width="534" alt="MusicPlayer" src="https://user-images.githubusercontent.com/63166821/78679652-2e749600-78f3-11ea-8c86-33c344035cc5.png">

You also need to enable Music Player Controller API and fill in the Media Library Usage Descitbiont.

<img width="524" alt="MusicPlayer2" src="https://user-images.githubusercontent.com/63166821/78679659-2fa5c300-78f3-11ea-8565-dee7a30e9037.png">

### Overview

Create an instance of a music player to play media items in your app. There are two types of music player:

*   An **_application music player_** plays music locally within your app. It is not aware of the Music app’s now-playing item, nor does it affect the Music app’s state. There are two application music players: **ApplicationMusicPlayer** and **ApplicationQueuePlayer**. The application queue player provides greater control over the contents of the queue and is the preferred player.

*   The **_system music player_** employs the built-in Music app on your behalf. On instantiation, it takes on the current Music app state, such as the identification of the now-playing item. If a user switches away from your app while music is playing, that music continues to play. The Music app then has your music player’s most recently-set repeat mode, shuffle mode, playback state, and now-playing item.

### Use Example

First of all, you need to create an instance of [ISN_MPMusicPlayerController](https://api.stansassets.com/ios-native/SA.iOS.MediaPlayer.ISN_MPMusicPlayerController.html), you can use one of the 3 options, based on your application needs. The [ISN_MPMusicPlayerController](https://api.stansassets.com/ios-native/SA.iOS.MediaPlayer.ISN_MPMusicPlayerController.html) class is based on iOS [MPMusicPlayerController](https://developer.apple.com/documentation/mediaplayer/mpmusicplayercontroller?language=objc) class. Let us know if there is some feature that you are missing comparing to full iOS API

### System music player
```csharp
using SA.iOS.MediaPlayer;
...

var player = ISN_MPMusicPlayerController.SystemMusicPlayer;
```
### Application music player
```csharp
using SA.iOS.MediaPlayer;
...

var player = ISN_MPMusicPlayerController.ApplicationMusicPlayer;
```
### Application queue player
```csharp
using SA.iOS.MediaPlayer;
...

var player = ISN_MPMusicPlayerController.ApplicationQueuePlayer;
```
Once you have an [ISN_MPMusicPlayerController](https://api.stansassets.com/ios-native/SA.iOS.MediaPlayer.ISN_MPMusicPlayerController.html) instance you can control playback using the class available methods.

## Current Track Info
The current track info is represented as [ISN_MPMediaItem](https://api.stansassets.com/ios-native/SA.iOS.MediaPlayer.ISN_MPMediaItem.html) object which is based on [MPMediaItem](https://developer.apple.com/documentation/mediaplayer/mpmediaitem?language=objc) native class. Let us know if there is some feature that you are missing compared to [MPMediaItem](https://developer.apple.com/documentation/mediaplayer/mpmediaitem?language=objc). The code snippet below shows ho yo retrieve information of the current track from the player.
```csharp
using SA.iOS.MediaPlayer;
...

var player = ISN_MPMusicPlayerController.SystemMusicPlayer;
ISN_MPMediaItem item = player.NowPlayingItem;

Debug.Log("item.Title: " + item.Title);
Debug.Log("item.Artist: " + item.Artist);
Debug.Log("item.AlbumTitle: " + item.AlbumTitle);
Debug.Log("item.Composer: " + item.Composer);
Debug.Log("item.Genre: " + item.Genre);
Debug.Log("item.Lyrics: " + item.Lyrics);
```
### Playback Notifications

You can subscribe to the media player playback notification via the [Notification Center](https://github.com/StansAssets/com.stansassets.ios-native/wiki/Notification-Center). You also might want to begin generating playback notifications using the [BeginGeneratingPlaybackNotifications](https://api.stansassets.com/ios-native/SA.iOS.MediaPlayer.ISN_MPMusicPlayerController.html#SA_iOS_MediaPlayer_ISN_MPMusicPlayerController_BeginGeneratingPlaybackNotifications) method. The code snippet below dementates hot to subscribe to the [NowPlayingItemDidChange](https://api.stansassets.com/ios-native/SA.iOS.MediaPlayer.ISN_MPMusicPlayerController.html#SA_iOS_MediaPlayer_ISN_MPMusicPlayerController_NowPlayingItemDidChange) and [PlaybackStateDidChange](https://api.stansassets.com/ios-native/SA.iOS.MediaPlayer.ISN_MPMusicPlayerController.html#SA_iOS_MediaPlayer_ISN_MPMusicPlayerController_PlaybackStateDidChange) player events.
```csharp
using SA.iOS.Foundation;
using SA.iOS.MediaPlayer;
...

var player = ISN_MPMusicPlayerController.SystemMusicPlayer;
player.BeginGeneratingPlaybackNotifications();

var center = ISN_NSNotificationCenter.DefaultCenter;
center.AddObserverForName(ISN_MPMusicPlayerController.NowPlayingItemDidChange, 
    (ISN_NSNotification notification) => {
        Debug.Log("MusicPlayer Now Playing Item Did Change");
});

center.AddObserverForName(ISN_MPMusicPlayerController.PlaybackStateDidChange,
   (ISN_NSNotification notification) => {
       Debug.Log("MusicPlayer Playback State Did Change");
});
```
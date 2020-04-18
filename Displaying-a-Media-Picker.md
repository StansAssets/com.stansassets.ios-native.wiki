Let users choose the music they want to play by displaying a media picker interface from within your app.
---
Overview
Adding a media-picker view controller to your app allows users to choose music items from their Apple Music library without leaving your app. You can configure the media picker to accept single or multiple items from the user.

Important

Your app's Info.plist file must include the [NSAppleMusicUsageDescription](NSAppleMusicUsageDescription) key prior to accessing the user's music library. If that key is not present, displaying the media picker will cause your app to exit.
Let users choose the music they want to play by displaying a media picker interface from within your app.

## Overview
Adding a media-picker view controller to your app allows users to choose music items from their Apple Music library without leaving your app. You can configure the media picker to accept single or multiple items from the user.

 
>**Importan:t**
>Your app's Info.plist file must include the [NSAppleMusicUsageDescription](NSAppleMusicUsageDescription) key prior to accessing the user's music library. If that key is not present, displaying the media picker will cause your app to exit.

## Add the Media-Picker View Controller
Set the media-picker view controller as a popover presentation controller when you target an iPad. Set the source view and delegate, and present the media picker. In this example, the media picker allows the user to select multiple items.
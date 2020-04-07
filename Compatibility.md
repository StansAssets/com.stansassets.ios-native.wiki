The IOS Native Pro plugin is 100% with any other plugins you want to use.

The only restriction is the [App Delegate](https://unionassets.com/ios-native-pro/manual#app-delegate) API. In order to implement this API, we had to override and extend from IOS **UnityAppController.** This means, that when IOS Native App delegate is enabled, you can't use another plugin that wants to override **UnityAppController.** The result will be a plugins conflict. Offcourse when [App Delegate](https://unionassets.com/ios-native-pro/manual#app-delegate) API is turned off, nothing is overridden.

### Dependencies

The IOS Native Pro plugin is part of Stan's Asset Native Plugins family. Just keep this in mind when [update](https://github.com/StansAssets/com.stansassets.ios-native/wiki/How-to-update).
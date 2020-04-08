Entitlements file confer specific capabilities or security permissions to your iOS or macOS app.

Normally the entitlements file is created automatically (if necessary) based on your XCode settings. The entitlements file is generated using the [ProjectCapabilityManager](https://docs.unity3d.com/ScriptReference/iOS.Xcode.ProjectCapabilityManager.html). Due to know issues with [ProjectCapabilityManager](https://docs.unity3d.com/ScriptReference/iOS.Xcode.ProjectCapabilityManager.html) entitlements file generation and to provide you more flexibility you can specify the entitlements file manually.

In order to provide pre-defined entitlements file, switch Entitlements generation mode to **"Manual"** and provide pre-defined entitlements file. See the screenshot below:

![EntitlementsFile](https://user-images.githubusercontent.com/63166821/78680222-e6a23e80-78f3-11ea-9885-5b34353db6c9.jpg)
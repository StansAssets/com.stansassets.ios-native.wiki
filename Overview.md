The IOS Native plugin is shipped with a built-in [IOS Deploy](/redirect?url=https%3A%2F%2Fassetstore.unity.com%2Fpackages%2Ftools%2Futilities%2Fios-deploy-21338) plugin inside. The idea is, that you do not have to do any manual modification with XCode project once the application is built. And to achieve it we have own SDK, that is based on Unity [PBXProject](/redirect?url=https%3A%2F%2Fdocs.unity3d.com%2FScriptReference%2FiOS.Xcode.PBXProject.html) API. So why not give you nice visual UI to set up XCode various XCode project settings.

Apart from a wrapper around [PBXProject](/redirect?url=https%3A%2F%2Fdocs.unity3d.com%2FScriptReference%2FiOS.Xcode.PBXProject.html) API, the **IOS Deploy** plugin provides features that not yet available with [PBXProject](/redirect?url=https%3A%2F%2Fdocs.unity3d.com%2FScriptReference%2FiOS.Xcode.PBXProject.html).

However, you do not have to use it. IOS Native plugin will use it internally and will make all the necessary modification to make sure you can you can use "Build & Run" and have not issued with "Cloud Build"

Open the XCode tab of plugin editor settings to find see all the variety of features. You will find a more detailed description of the plugin XCode API & features inside [XCode](https://unionassets.com/ios-native-pro/manual#xcode) documentation Section.

![Overview](https://user-images.githubusercontent.com/63166821/78679944-8b704c00-78f3-11ea-90f3-957dbd547532.jpg)
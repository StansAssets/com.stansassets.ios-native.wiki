### Before you begin

*   Make sure That Social API is enabled under the [plugin editor settings](https://github.com/StansAssets/com.stansassets.ios-native/wiki/How-to-use-IOS-Native-Pro#manage-features).
*   ![Facebook](https://user-images.githubusercontent.com/63166821/78598219-9aa1bc00-7857-11ea-83b5-a98219bb7ee3.png)
*   Make sure, that [Texture2D](https://docs.unity3d.com/ScriptReference/Texture2D.html) you trying to share is [Readable](https://docs.unity3d.com/ScriptReference/TextureImporter-isReadable.html).

### Code Snippets

**Text sharing:**
```csharp
    using SA.iOS.Social;
    ...
    ISN_Whatsapp.Post("my text");
```
**Image sharing:**
```csharp
    using SA.iOS.Social;
    ...
    ISN_Whatsapp.Post(screenshot);
```
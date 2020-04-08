### Before you begin

*   Make sure That Social API is enabled under the [plugin editor settings](https://github.com/StansAssets/com.stansassets.ios-native/wiki/How-to-use-IOS-Native-Pro#manage-features).
*   ![Facebook](https://user-images.githubusercontent.com/63166821/78598219-9aa1bc00-7857-11ea-83b5-a98219bb7ee3.png)
*   Make sure, that [Texture2D](https://docs.unity3d.com/ScriptReference/Texture2D.html) you trying to share is [Readable](https://docs.unity3d.com/ScriptReference/TextureImporter-isReadable.html).

### Code Snippets

The code snippet below will demonstrate Facebook posting example:
```csharp
    using SA.iOS.Social;
    ...
    ISN_Facebook.Post("My app Screenshot", screenshot);
```
We can also find out posting result:
```csharp
    using SA.iOS.Social;
    ...

    public void PostScreenshot() {
        ISN_Facebook.Post("My app Screenshot", screenshot, HandleOnFacebookPostResult);       
    }

    private void HandleOnFacebookPostResult(SA_Result result) {
        if(result.IsSucceeded) {
            Debug.Log("Post Success!");
        } else {
            Debug.Log("Post Failed!");
        }
    }
```
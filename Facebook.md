### Before you begin

*   Make sure That Social API is enabled under the [plugin editor settings](https://unionassets.com/ios-native-pro/how-to-use-603#manage-features).
*   ![](https://d19oqafiwfkr0c.cloudfront.net/content-image/original-41954f3e-5bdb52b90b3f8.jpg)
*   Make sure, that [Texture2D](/redirect?url=https%3A%2F%2Fdocs.unity3d.com%2FScriptReference%2FTexture2D.html) you trying to share is [Readable](/redirect?url=https%3A%2F%2Fdocs.unity3d.com%2FScriptReference%2FTextureImporter-isReadable.html).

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
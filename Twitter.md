### Before you begin

*   Make sure That Social API is enabled under the [plugin editor settings](https://github.com/StansAssets/com.stansassets.ios-native/wiki/How-to-use-IOS-Native-Pro#manage-features).
*   ![Facebook](https://user-images.githubusercontent.com/63166821/78598219-9aa1bc00-7857-11ea-83b5-a98219bb7ee3.png)
*   Make sure, that [Texture2D](https://docs.unity3d.com/ScriptReference/Texture2D.html) you trying to share is [Readable](https://docs.unity3d.com/ScriptReference/TextureImporter-isReadable.html).

### Code Snippets

For a twitter post, you may provide text, URL and a picture as [Texture2D](https://docs.unity3d.com/ScriptReference/Texture2D.html). See the method described below:
```csharp
    using SA.iOS.Social;
    ...
    ISN_Twitter.Post("My app Screenshot", "htpp://myUrl.com", screenshot);
```
You may also subscribe to a competition event to find out if a user has posted to Twitter. See the code snippet below:
```csharp
    using SA.iOS.Social;
    ...
    public void ShareTwitter() {
        ISN_Twitter.Post("My app Screenshot", "htpp://myUrl.com", screenshot, HandleOnTwitterPostResult);
    }

    void HandleOnTwitterPostResult(SA_Result result) {
        if(result.IsSucceeded) {
            Debug.Log("Post Success!");
        } else {
            Debug.Log("Post Failed!");
        }
    }
```
You can also post gif image to the twitter feed providing gif image device path.
```csharp
    ISN_Twitter.PostGif("My Gif", "gif file path");
```
Please, note that posting process will run in background and may take a while. The same OnPostResult action will be fired once a post request is completed.
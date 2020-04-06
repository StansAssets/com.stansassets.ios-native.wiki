### Before you begin

*   Make sure That Social API is enabled under the [plugin editor settings](https://unionassets.com/ios-native-pro/how-to-use-603#manage-features).
*   ![Facebook](https://user-images.githubusercontent.com/63166821/78598219-9aa1bc00-7857-11ea-83b5-a98219bb7ee3.png)
*   Make sure, that [Texture2D](https://unionassets.com/redirect?url=https%3A%2F%2Fdocs.unity3d.com%2FScriptReference%2FTexture2D.html) you trying to share is [Readable](https://unionassets.com/redirect?url=https%3A%2F%2Fdocs.unity3d.com%2FScriptReference%2FTextureImporter-isReadable.html).

### Code Snippets

![](data:image/gif;base64,R0lGODlhAQABAPABAP///wAAACH5BAEKAAAALAAAAAABAAEAAAICRAEAOw==)The code snippet below demonstrates E-mail posting example:
```csharp
    using SA.iOS.Social;
    ...

    ISN_Mail.Send("Mail Subject", "Mail Body", "mail@gmail.com", screenshot);
```
We can also find out posting result
```csharp
    using SA.iOS.Social;
    ...

    ISN_Mail.Send("Mail Subject", "Mail Body", "mail@gmail.com", screenshot, HandleOnMailPostResult);

    void HandleOnMailPostResult(SA_Result result) {
        if(result.IsSucceeded) {
            Debug.Log("Mail Sent");
        } else {
            Debug.Log("Mail Failed");
        }
    }
```
**Note**: You can also use HTML format for your e-mail. See the example below:
```csharp
    using SA.IOSNative.Social;
    ...
    ISN_Mail.Send("Mail Subject", "Mail Body  <strong> text html </strong> ", "mail@gmail.com", screenshot);
```
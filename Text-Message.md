### Before you begin

*   Make sure That Social API is enabled under the [plugin editor settings](https://unionassets.com/ios-native-pro/how-to-use-603#manage-features).
*   ![Facebook](https://user-images.githubusercontent.com/63166821/78598219-9aa1bc00-7857-11ea-83b5-a98219bb7ee3.png)
*   Make sure, that [Texture2D](https://unionassets.com/redirect?url=https%3A%2F%2Fdocs.unity3d.com%2FScriptReference%2FTexture2D.html) you trying to share is [Readable](https://unionassets.com/redirect?url=https%3A%2F%2Fdocs.unity3d.com%2FScriptReference%2FTextureImporter-isReadable.html).

### Code Snippets

Use the following methods of ISN_TextMessage for composing and sending text message.
```csharp
    void Send(string body, string recipient, Action<TextMessageComposeResult> callback = null);
    void Send(string body, string recipient, Texture2D image, Action<TextMessageComposeResult> callback = null);
    void Send(string body, string recipient, Texture2D[] images, Action<TextMessageComposeResult> callback = null);
    void Send(string body, string[] recipients, Action<TextMessageComposeResult> callback = null);
    void Send(string body, string[] recipients, Texture2D image, Action<TextMessageComposeResult> callback = null);
    void Send(string body, string[] recipients, Texture2D[] images, Action<TextMessageComposeResult> callback = null);
```
See the sending example below:
```csharp
    using SA.iOS.Social;
    ...

    ISN_TextMessage.Send("Hello Google", "+18773555787", HandleOnTextMessageResult);

    void HandleOnTextMessageResult(TextMessageComposeResult result) {
        Debug.Log("Message result: " + result);
    }
```
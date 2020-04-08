Your app must obtain permission from the user before accessing the calendar database: an app must never directly modify the calendar database on its own. [`ISN_EKSaveResult`](https://api.stansassets.com/ios-native/SA.iOS.EventKit.ISN_EKSaveResult.html) is the application’s point of contact for accessing calendar and reminder data.
```csharp
    using SA.iOS.EventKit;
```
To receive event data in iOS, you must request access to an entity type by using [`ISN_EKSaveResult`](https://api.stansassets.com/ios-native/SA.iOS.EventKit.ISN_EKSaveResult.html)
```csharp
    EKEventStore.Instance.RequestAccessToEvent((request) =>
    {
        if(request.IsSucceeded)
        {
            Debug.Log("We Initialized EventKit with event!");
        }
        else
        {
            Debug.Log("We have error at initialized EventKit with event- " + request.Error.FullMessage);
        }
    });
```
for `Events` and
```csharp
    EKEventStore.Instance.RequestAccessToReminder((request) =>
    {
        if(request.IsSucceeded)
        {
            Debug.Log("We Initialized EventKit with reminder!");
        }
        else
        {
            Debug.Log("We have error at initialized EventKit with reminder - " + request.Error.FullMessage);
        }
    });
```
for `Reminders.`

This will show dialog window for user where he can give or denied access to [`ISN_EKSaveResult`](https://api.stansassets.com/ios-native/SA.iOS.EventKit.ISN_EKSaveResult.html) functionality for `Events` and `Reminders`. Text thay user will see you can set here:

![AccessingtheEventStore](https://user-images.githubusercontent.com/63166821/78686686-050c3800-78fc-11ea-9f63-eb47605f3e93.png)


After all this you can use [`ISN_EKSaveResult`](https://api.stansassets.com/ios-native/SA.iOS.EventKit.ISN_EKSaveResult.html) functionality.
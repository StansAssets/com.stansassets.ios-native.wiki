Local notifications give you a way to alert the user at times when your app might not be running. You schedule local notifications at the time when your app is running either in the foreground or background. After scheduling a notification, the system takes on the responsibility of delivering the notification to the user at the appropriate time. Your app does not need to be running for the system to deliver the notification.

If your app is not running, or if it is in the background, the system displays local notifications directly to the user. The system can alert the user with an alert panel or banner, with a sound, or by badging your app’s icon. If your app provides a notification content app extension, the system can even use your custom interface to alert the user. If your app is in the foreground when a notification arrives, the system gives your app the opportunity to handle the notification internally.

## Configuring a Local Notification

The steps for configuring a local notification are as follows:

1.  Create and configure a [ISN_UNNotificationContent](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNNotificationContent.html) object with the notification details.

2.  Create a [ISN_UNCalendarNotificationTrigger](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNCalendarNotificationTrigger.html), [ISN_UNTimeIntervalNotificationTrigger](http://developer.apple.com/documentation/usernotifications/untimeintervalnotificationtrigger), or [ISN_UNLocationNotificationTrigger](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNLocationNotificationTrigger.html) object to describe the conditions under which the notification is delivered.

3.  Create a [ISN_UNNotificationRequest](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNNotificationRequest.html) object with the content and trigger information.

4.  Call the [AddNotificationRequest](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNUserNotificationCenter.html#SA_iOS_UserNotifications_ISN_UNUserNotificationCenter_AddNotificationRequest_SA_iOS_UserNotifications_ISN_UNNotificationRequest_Action_SA_Result__) method to schedule the notification; see [Scheduling Local Notifications for Delivery](https://github.com/StansAssets/com.stansassets.ios-native/wiki/Scheduling-Notifications#scheduling-local-notifications-for-delivery)

When creating the content for a notification, fill in the properties of the [ISN_UNNotificationContent](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNNotificationContent.html) object that reflect the type of interaction you want with the user. For example, fill in the [`title`](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNNotificationContent.html#SA_iOS_UserNotifications_ISN_UNNotificationContent_Title) and [`body`](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNNotificationContent.html#SA_iOS_UserNotifications_ISN_UNNotificationContent_Body) properties when you want to display an alert. The system uses the information you provide to determine how to interact with the user. You can also use the data in this object when handling a local notification that has been delivered to your app.

After creating the notification content, create a trigger object that defines when to deliver the notification. The User Notifications framework provides both time-based and location-based triggers. Configure the trigger with the required conditions and use that object plus your content to create the [ISN_UNNotificationRequest](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNNotificationRequest.html) object.

The code snippet below shows how to create and configure a local notification related to an alarm. The use of a [ISN_UNCalendarNotificationTrigger](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNCalendarNotificationTrigger.html) causes the notification to be delivered at a specific date or time, which in this example is the next time the clock reaches 7:00 in the morning.
```csharp
    using SA.iOS.Foundation;
    using SA.iOS.UserNotifications;
    ...
    var content = new ISN_UNNotificationContent();
    content.Title = "Wake up!";
    content.Body = "Rise and shine! It's morning time!";

    ISN_NSDateComponents date = new ISN_NSDateComponents();
    date.Hour = 7;
    date.Minute = 0;

    var trigger = new ISN_UNCalendarNotificationTrigger(date, false);

    // Create the request object.
    string identifier = "MorningAlarm";
    var request = new ISN_UNNotificationRequest(identifier, content, trigger)
```
Or there is another example of how you may trigger a notification that will be fired in 2 seconds.
```csharp
    using SA.iOS.UserNotifications;
    ...

    var content = new ISN_UNNotificationContent();
    content.Title = "Wake up!";
    content.Body = "Rise and shine! It's morning time!";

    int seconds = 2;
    bool repeats = false;
    var trigger = new ISN_UNTimeIntervalNotificationTrigger(seconds, repeats);

    // Create the request object.
    string identifier = "IntervalAlarm";
    var request = new ISN_UNNotificationRequest(identifier, content, trigger);
```
You may also use location as a Trigger. Make sure that Core Location framework is enabled with the plugin settings before using this type of trigger.
```csharp
    using SA.iOS.CoreLocation;
    using SA.iOS.UserNotifications;
    ...

    var content = new ISN_UNNotificationContent();
    content.Title = "Hello";
    content.Body = "Hello_message_body";
    content.Sound = ISN_UNNotificationSound.DefaultSound;

    var center = new ISN_CLLocationCoordinate2D(37.335400f, -122.009201f);
    var region = new ISN_CLCircularRegion(center, 2000f, "Headquarters");

    region.NotifyOnEntry = true;
    region.NotifyOnExit = false;

    // Deliver the notification in five seconds.
    var trigger = new ISN_UNLocationNotificationTrigger(region, repeats: false);

    var request = new ISN_UNNotificationRequest("FiveSecond", content, trigger);

    // Schedule the notification.
    ISN_UNUserNotificationCenter.AddNotificationRequest(request, (result) => {
        Debug.Log("AddNotificationRequest: " + result.IsSucceeded);
    });
```
Providing an identifier for the [ISN_UNNotificationRequest](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNNotificationRequest.html) object gives you a way to identify local notifications after they have been scheduled. You can use identifiers to look up pending requests later and to cancel them before they are delivered. For more information on scheduling and canceling requests, see [Scheduling Local Notifications for Delivery](https://github.com/StansAssets/com.stansassets.ios-native/wiki/Scheduling-Notifications#scheduling-local-notifications-for-delivery).

### Add a badge to notification

Use [`badge`](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNNotificationContent.html#SA_iOS_UserNotifications_ISN_UNNotificationContent_Badge) property of the [`ISN_UNNotificationContent`](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNNotificationContent.html). When the number is greater than `0`, the system displays the badge with the specified number. When the value in this property is `0`, the system leaves the current badge unchanged.
```csharp
    using SA.iOS.UserNotifications;
    ...

    var content = new ISN_UNNotificationContent();
    content.Title = "Wake up!";
    content.Body = "Rise and shine! It's morning time!";
    content.Badge = 1;
```
**Note:** Make sure you have permission to use notifications badges.
```csharp
    using SA.iOS.UserNotifications;
    ...

    var options = ISN_UNAuthorizationOptions.Alert | ISN_UNAuthorizationOptions.Sound | ISN_UNAuthorizationOptions.Badge;
    ISN_UNUserNotificationCenter.RequestAuthorization(options, (result) =>
    {
        //Check permissions request result here
    });
```
Once your application is launched, you can control badges number using the [ISN_UIApplication.ApplicationBagesNumber](https://api.stansassets.com/ios-native/SA.iOS.UIKit.ISN_UIApplication.html#SA_iOS_UIKit_ISN_UIApplication_ApplicationIconBadgeNumber)

### Adding a Sound to the Notification Content

If you want a local notification to play a sound when it is delivered, assign a value to the [`sound`](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNNotificationContent.html#SA_iOS_UserNotifications_ISN_UNNotificationContent_Sound) property of your [ISN_UNNotificationContent](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNNotificationContent.html) object. You specify sounds using a [ISN_UNNotificationSound](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNNotificationSound.html) object, which lets you play either a custom sound or the default notification sound. Custom sounds must be added to the XCode project before they can be played. Use the IOS Native settings as shown on the screenshot below:

![SchedulingNotifications](https://user-images.githubusercontent.com/63166821/78609213-ed38a380-786a-11ea-91dd-1e37bcf76181.jpg)

To play the default sound, create the sound file and assign it to your notification content. For example:
```csharp
    content.Sound = ISN_UNNotificationSound.DefaultSound;
```
When specifying custom sounds, specify only the filename of the sound file that you want to be played. If the system finds a suitable sound file with the name you provided, it plays that sound when delivering the notification. If the system does not find a suitable sound file, it plays the default sound.
```csharp
    content.Sound = ISN_UNNotificationSound.SoundNamed("MySound.wav");
```
### Scheduling Local Notifications for Delivery

To schedule a local notification for delivery, create your [ISN_UNNotificationRequest](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNNotificationRequest.html) object and call the AddNotificationRequest method of [ISN_UNUserNotificationCenter](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNUserNotificationCenter.html). The system schedules local notifications asynchronously, calling your callback block when scheduling is complete or when an error occurs. The code snippet below shows how to schedule a local notification for delivery. The code in this example completes the scheduling of the notification created in the previous chapter.
```csharp
    using SA.iOS.UserNotifications;
    ...
    ISN_UNUserNotificationCenter.AddNotificationRequest(request, (result) => {
        if(result.IsSucceeded) {
            Debug.Log("Notification Request Added. ");
        } else {
            Debug.Log("Error: " + result.Error.Message);
        }
    });
```
## Canceling Notifications

Scheduled local notifications remain active until they are unscheduled by the system or until you cancel them explicitly. The system unschedules notifications automatically after they are delivered unless the notification’s trigger is configured to repeat.

It's good practice to cancel all pending notifications once your app is launched and re-schedule new ones. By implementing this little trick, you can make sure that the user will not get notifications while your application running. There are several methods you can operate.

If you need to remove already delivered notification. You may use the [**RemoveDeliveredNotification(int Identifier)**](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNUserNotificationCenter.html#SA_iOS_UserNotifications_ISN_UNUserNotificationCenter_RemoveDeliveredNotifications_System_String___) method for that purpose:
```csharp
    using SA.iOS.UserNotifications;;
    ...

    //provide notification id
    ISN_UNUserNotificationCenter.RemoveDeliveredNotifications(101);

    //or multiple ids
    ISN_UNUserNotificationCenter.RemoveDeliveredNotifications(10, 101, 504);
```
Or you can remove all of the delivered notifications with the [**RemoveAllDeliveredNotifications**](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNUserNotificationCenter.html#SA_iOS_UserNotifications_ISN_UNUserNotificationCenter_RemoveAllDeliveredNotifications) method.
```csharp
    using SA.CrossPlatform.Notifications;
    ...

    ISN_UNUserNotificationCenter.RemoveAllDeliveredNotifications();
```
To cancel an individual notification before it is delivered, or to cancel a repeating notification, call the [**RemovePendingNotificationRequests**](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNUserNotificationCenter.html#SA_iOS_UserNotifications_ISN_UNUserNotificationCenter_RemovePendingNotificationRequests_SA_iOS_UserNotifications_ISN_UNNotificationRequest___) method of [ISN_UNUserNotificationCenter](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNUserNotificationCenter.html). The notification being canceled must have an [**identifier**](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNNotificationRequest.html#SA_iOS_UserNotifications_ISN_UNNotificationRequest_Identifier) assigned to its [ISN_UNNotificationRequest](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNNotificationRequest.html) object. use [**RemovePendingNotification(int Identifier)**](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNUserNotificationCenter.html#SA_iOS_UserNotifications_ISN_UNUserNotificationCenter_RemovePendingNotificationRequests_SA_iOS_UserNotifications_ISN_UNNotificationRequest___) method
```csharp
    using SA.iOS.UserNotifications;;
    ...

    //provide notification id
    ISN_UNUserNotificationCenter.RemovePendingNotificationRequests(101);

    //or multiple ids
    ISN_UNUserNotificationCenter.RemovePendingNotificationRequests(10, 101, 504);
```
To cancel all pending local notifications, regardless of whether they have a request identifier, call the [**RemoveAllPendingNotificationRequests**](https://api.stansassets.com/ios-native/SA.iOS.UserNotifications.ISN_UNUserNotificationCenter.html#SA_iOS_UserNotifications_ISN_UNUserNotificationCenter_RemoveAllPendingNotificationRequests) method instead.
```csharp
    using SA.iOS.UserNotifications;;
    ...

    ISN_UNUserNotificationCenter.RemoveAllPendingNotificationRequests(101);
```
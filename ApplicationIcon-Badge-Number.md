If you wonder how to add a number to your app icon, looking something like this:

![](https://d19oqafiwfkr0c.cloudfront.net/content-image/original-41fa415c-5ada6ec41aa31.jpg)

This is the exact API you were looking for, and you can set a number of application badges as easy as shown on a code snippet below:
```csharp
    using SA.iOS.UIKit;
    ...
    ISN_UIApplication.ApplicationIconBadgeNumber = 5;
```
If you want to remove it, simply set badges number to zero:
```csharp
    using SA.iOS.UIKit;
    ...
    ISN_UIApplication.ApplicationIconBadgeNumber = 5;
```
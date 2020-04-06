If you wonder how to add a number to your app icon, looking something like this:

![ApplicationIconBadgeNumber](https://user-images.githubusercontent.com/63166821/78595103-1862c900-7852-11ea-877c-acafae235264.png)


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
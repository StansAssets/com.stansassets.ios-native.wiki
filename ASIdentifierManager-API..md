This API is expected to be used by developers who are implementing a system for serving ads. Typically these organizations provide app developers with the code that interacts with this class.  
In order to get [`advertisingIdentifier`](https://api.stansassets.com/ios-native/SA.iOS.AdSupport.ISN_ASIdentifierManager.html#SA_iOS_AdSupport_ISN_ASIdentifierManager_AdvertisingIdentifier) and [`advertisingTrackingEnabled`](https://api.stansassets.com/ios-native/SA.iOS.AdSupport.ISN_ASIdentifierManager.html#SA_iOS_AdSupport_ISN_ASIdentifierManager_AdvertisingTrackingEnabled) you need to use [`SharedManager`](https://api.stansassets.com/ios-native/SA.iOS.AdSupport.ISN_ASIdentifierManager.html#SA_iOS_AdSupport_ISN_ASIdentifierManager_SharedManager) - a shared instance of the [`ISN_ASIdentifierManager`](https://api.stansassets.com/ios-native/SA.iOS.AdSupport.ISN_ASIdentifierManager.html) class.

### Advertising Tracking

Check whether advertising tracking is limited using the [`advertisingTrackingEnabled`](https://api.stansassets.com/ios-native/SA.iOS.AdSupport.ISN_ASIdentifierManager.html#SA_iOS_AdSupport_ISN_ASIdentifierManager_AdvertisingTrackingEnabled) property.
```csharp
    ISN_ASIdentifierManager.SharedManager.AdvertisingTrackingEnabled
```
### Advertising Identifier

Get the advertising identifier using the [`advertisingIdentifier`](https://api.stansassets.com/ios-native/SA.iOS.AdSupport.ISN_ASIdentifierManager.html#SA_iOS_AdSupport_ISN_ASIdentifierManager_AdvertisingIdentifier) property (note that when ad tracking is limited, the value of the advertising identifier is `00000000-0000-0000-0000-000000000000`).
```csharp
    ISN_ASIdentifierManager.SharedManager.AdvertisingIdentifier
```
Unlike the [`identifierForVendor`](https://unionassets.com/iosnative/advertising-identifier-550) property of the [`UIDevice`](https://unionassets.com/iosnative/device-info-510), the same value is returned to all vendors. This identifier may change—for example, if the user erases the device—so you should not cache it.

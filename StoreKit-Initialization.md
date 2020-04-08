After you filled up all your app in-game products with iTunesConnect, as was shown in the previous [article](https://github.com/StansAssets/com.stansassets.ios-native/wiki/iTunes-Connect-Setup), you can now implement it in your game.

## Enabling StoreKit

Before you begin, you need to enable StoreKit framework and add the same in-app purchases that you have inside iTunes Connect console. with IOS Native editor settings window. You can bring up this window using main menu command:

_Stan's Assets -> IOS Native -> Settings_

_<img width="400" alt="storekit" src="https://user-images.githubusercontent.com/63166821/78591682-82786f80-784c-11ea-9281-9ff4034e8efa.png">_

**Note:** As you may notice you can fill in some initial product info. But as soon as products data delivered from Apple Server after you complete initialization process. That data will be overridden.

Ther is just a few things you should know:

*   Apple does not provide an image to a product, so we added that filed just for your connivance.
*   Pirce Tires you see is only an editor filed. Do not use it runtime.
*   Feel free to use any property of [ISN_SKProduct](https://api.stansassets.com/ios-native/SA.iOS.StoreKit.ISN_SKProduct.html) once initialization is done.

## Connecting to Payment Server

Before you can start any purchase flow, you need to connect to the Apple Payment server. Also keep in mind, that an iPhone can be restricted from accessing the Apple App Store. For example, parents can restrict their children’s ability to purchase additional content. Your application should confirm that the user is allowed to authorize payments before adding a payment to the queue. Your application may also want to alter its behavior or appearance when the user is not allowed to authorize payments. You can check if a user is allowed to make payments with the [**CanMakePayments**](https://api.stansassets.com/ios-native/SA.iOS.StoreKit.ISN_SKPaymentQueue.html#SA_iOS_StoreKit_ISN_SKPaymentQueue_CanMakePayments) property.
```csharp
    using SA.iOS.StoreKit;
    ...
    bool canMakePayments = ISN_SKPaymentQueue.CanMakePayments;
```
To Initializes the Store Kit with the set of previously defined products inside IOS Native Setting Window us the [**Init**](https://api.stansassets.com/ios-native/SA.iOS.StoreKit.ISN_SKPaymentQueue.html#SA_iOS_StoreKit_ISN_SKPaymentQueue_Init_Action_SA_iOS_StoreKit_ISN_SKInitResult__) method. In case you want to define product via code, use the [**RegisterProduct**](https://api.stansassets.com/ios-native/SA.iOS.StoreKit.ISN_SKPaymentQueue.html#SA_iOS_StoreKit_ISN_SKPaymentQueue_RegisterProduct_SA_iOS_StoreKit_ISN_SKProduct_) method. You need to do this prior calling the [**Init**](https://api.stansassets.com/ios-native/SA.iOS.StoreKit.ISN_SKPaymentQueue.html#SA_iOS_StoreKit_ISN_SKPaymentQueue_Init_Action_SA_iOS_StoreKit_ISN_SKInitResult__) method.

Example how to define products via code:
```csharp
    using SA.iOS.StoreKit;
    ...
    string SMALL_PACK = "your.product.id1.here";
    string NC_PACK = "your.product.id2.here";
    ISN_SKPaymentQueue.RegisterProductId(SMALL_PACK);
    ISN_SKPaymentQueue.RegisterProductId(NC_PACK);
```
StoreKit initialization example:
```csharp
    using SA.iOS.StoreKit;
    ...
    ISN_SKPaymentQueue.Init((ISN_SKInitResult result) => {
    	Debug.Log("result.Products.Count " + result.Products.Count);
    	Debug.Log("result.InvalidProductIdentifiers.Count " + result.InvalidProductIdentifiers.Count);
    });
```
The initialization result is represented as the [ISN_SKInitResult](https://api.stansassets.com/ios-native/SA.iOS.StoreKit.ISN_SKInitResult.html) object instance. You can only interact with products that were a part of [ISN_SKInitResult](https://api.stansassets.com/ios-native/SA.iOS.StoreKit.ISN_SKInitResult.html) object [Products](https://api.stansassets.com/ios-native/SA.iOS.StoreKit.ISN_SKInitResult.html#SA_iOS_StoreKit_ISN_SKInitResult_Products) array. Products that weren't recognized by Apple will be listed inside [InvalidProductIdentifiers](https://api.stansassets.com/ios-native/SA.iOS.StoreKit.ISN_SKInitResult.html#SA_iOS_StoreKit_ISN_SKInitResult_InvalidProductIdentifiers) array.
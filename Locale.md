The [**ISN_NSLocale**](https://api.stansassets.com/ios-native/SA.iOS.Foundation.ISN_NSLocale.html) will provide an Information about linguistic, cultural, and technological conventions for use in formatting data for presentation.

The [**CurrentLocale**](https://api.stansassets.com/ios-native/SA.iOS.Foundation.ISN_NSLocale.html#SA_iOS_Foundation_ISN_NSLocale_CurrentLocale) property is representing the user's region settings at the time the property is read. The locale is formed from the settings for the current user’s chosen system locale overlaid with any custom settings the user has specified. Use this property when you need to rely on a consistent locale. A locale instance obtained this way does not change even when the user changes region settings.

See the code snippet below:
```csharp
    using SA.iOS.Foundation;
    ...
    var currentLocale = ISN_NSLocale.CurrentLocale;
    Debug.Log("currentLocale.Identifier: " + currentLocale.Identifier);
    Debug.Log("currentLocale.CountryCode: " + currentLocale.CountryCode);
    Debug.Log("currentLocale.CurrencyCode: " + currentLocale.CurrencyCode);
    Debug.Log("currentLocale.LanguageCode: " + currentLocale.LanguageCode);
    Debug.Log("currentLocale.CurrencySymbol: " + currentLocale.CurrencySymbol);
```
If you want a local instance that always reflects the current configuration, use the one provided by the [**AutoupdatingCurrentLocale**](https://api.stansassets.com/ios-native/SA.iOS.Foundation.ISN_NSLocale.html#SA_iOS_Foundation_ISN_NSLocale_AutoUpdatingCurrentLocale) property instead.
```csharp
    using SA.iOS.Foundation;
    ...
    var locale = ISN_NSLocale.AutoUpdatingCurrentLocale;
    Debug.Log("Identifier: " + locale.Identifier);
    Debug.Log("CountryCode: " + locale.CountryCode);
    Debug.Log("CurrencyCode: " + locale.CurrencyCode);
    Debug.Log("LanguageCode: " + locale.LanguageCode);
    Debug.Log("CurrencySymbol: " + locale.CurrencySymbol);
```
#### System Language

In the most use cases, you would probably want to know not the user current locale but also his current phone system language and preferred localization as well.

Users choose a primary language when configuring a device, as described in [Reviewing Language and Region Settings](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPInternational/SpecifyingPreferences/SpecifyingPreferences.html#//apple_ref/doc/uid/10000171i-CH12). Use this property to obtain the current user's ordered language.

For more information about language localization in your app, see [Language and Locale IDs](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPInternational/LanguageandLocaleIDs/LanguageandLocaleIDs.html#//apple_ref/doc/uid/10000171i-CH15).
```csharp
    using SA.iOS.Foundation;
    ...

    var preferredLanguage = ISN_NSLocale.PreferredLanguage;
    Debug.Log("preferredLanguage : " + preferredLanguage );
```
#### Preferred Language

Use preffered localization
```csharp
    using SA.iOS.Foundation;
    ...

    var preferredLocalization = ISN_NSBundle.MainBundle.PreferredLocalization;
    Debug.Log("PreferredLocalization: " + preferredLocalization);
```
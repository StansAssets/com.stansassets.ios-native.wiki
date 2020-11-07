The [ISN_CNContactStore](https://api.stansassets.com/ios-native/SA.iOS.Contacts.ISN_CNContactStore.html) class is a thread-safe class that can fetch and save contacts, groups, and containers.

### Fetch Phone Contacts

You may fetch all the contacts from user contact book with the [**FetchPhoneContacts**](https://api.stansassets.com/ios-native/SA.iOS.Contacts.ISN_CNContactStore.html#SA_iOS_Contacts_ISN_CNContactStore_FetchPhoneContacts_Action_SA_iOS_Contacts_ISN_CNContactsResult__) of the [ISN_CNContactStore](https://api.stansassets.com/ios-native/SA.iOS.Contacts.ISN_CNContactStore.html) class.
```csharp
using SA.iOS.Contacts 
...
ISN_CNContactStore.FetchPhoneContacts((result) => {
    if(result.IsSucceeded) {
        foreach(var contact in result.Contacts) {
            Debug.Log(contact.GivenName);
        }
    } else {
        Debug.Log("Error: " + result.Error.Message);
    }
});
```

#### Notes field.
When fetching contacts you may choose if you would also like to request the [CNContactNoteKey](https://developer.apple.com/documentation/contacts/cncontactnotekey) key. To do so, pass `includeNotes` parameter as `true`. The default value is `false`.

```csharp
using SA.iOS.Contacts 
...
var includeNotes = true;
ISN_CNContactStore.FetchPhoneContacts((result) => {
    if(result.IsSucceeded) {
        foreach(var contact in result.Contacts) {
            Debug.Log(contact.GivenName);
        }
    } else {
        Debug.Log("Error: " + result.Error.Message);
    }
}, includeNotes); 
```

Since IOS 13 to be able to fetch the note property in iOS, your app needs the [com.apple.developer.contacts.notes](https://developer.apple.com/documentation/bundleresources/entitlements/com_apple_developer_contacts_notes) entitlement.
Special thx to [@chris-o3h](https://github.com/chris-o3h) for pointing that out.
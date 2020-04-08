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
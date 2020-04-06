The [ISN_CNContactStore](https://unionassets.com/ios-native-pro/api-reference-637#isn_cncontactstore) class is a thread-safe class that can fetch and save contacts, groups, and containers.

### Fetch Phone Contacts

You may fetch all the contacts from user contact book with the **FetchPhoneContacts** of the [ISN_CNContactStore](https://unionassets.com/ios-native-pro/api-reference-637#isn_cncontactstore) class.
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
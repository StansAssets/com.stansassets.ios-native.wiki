In order to work with CloudKit, we have `ISN_CKRecord`, this an object that stores data for iCloud, in general, it is a dictionary of key-value pairs that you use to fetch and save your app's data. More about ISN_CKRecord and how you can create and work with them you can find [here](https://github.com/StansAssets/com.stansassets.ios-native/wiki/CloudKit-creating-records.).

Here I'll show you can save, fetch, and delete records. First of all, you need to use the CloudKit API, like this
```
using SA.iOS.CloudKit;
```

## Get database
Next, you need to choose a database that you planning to work with. It's a conduit for accessing and performing operations on the data of an app container.
You can get the database that you need from `ISN_CloudKitContainer`, this container is an encapsulation of content associated with an app, like this
```
var container = new ISN_CloudKitContainer();
var database = container.Private;
```
here you create a new instance of the container,  you just get access to one that you connected to by default.
Each container contains links to public, shared, and private databases for storing data. The contents of the public database are accessible to all users of the app, whereas the contents of the private database are by default visible only to the current user. Content that is specific to a single user usually belongs in that user’s private database, whereas app-related content that you provide (or that users want to share) belongs in the public database.

The public database is always available, regardless of whether the device has an active iCloud account. When no iCloud account is available, your app may fetch records from and query the public database, but it may not save changes. (Saving records to the public database requires an active iCloud account to identify the owner of those records.) Access to the private database always requires an active iCloud account on the device.
From the container you can get a database that you want, in the example above we get a `Private` database, but you can choose also `Public` or `Shared` database.

## Save records
When you created a record and got access to the database, as shown above, you can save it
```
database.SaveRecord(record, callback => {
    if (callback.State == ISN_CKResultType.Success) {
        text.text = "We saved this - "+recordID.RecordName+" record to DB";
    } else if (callback.State == ISN_CKResultType.Error) {
        text.text = "We have an error at saving this - "+recordID.RecordName+" record, error - " + callback.Description;
    }
});
```
as shown above, you save `record` by using `ISN_CKDatabase.SaveRecord(ISN_CKRecord record, Action<ISN_CKResult> callback)` where `record` is a record that you want to save and `callback` is just a callback of time `ISN_CKResult` that you get when an operation will be done. `ISN_CKResult` contains `State`, `Description`, and `Record` properties, where `State` is an enum that can be `Error` or `Success`, if `State` is `Error` then you can get this error description from `Description` property.

## Fetch records
You can fetch any record that you want by their recordID, you can find more info about it [here](https://github.com/StansAssets/com.stansassets.ios-native/wiki/CloudKit-creating-records.).
Here you can see an example of how you can fetch record
```
database.FetchRecordWithID(recordID, callback => {
    if (callback.State == ISN_CKResultType.Success) {
        // Record that was fetched you can get from callback result like this below.
        textString += "Name field is - "+callback.Record.GetStringValue("name")+".\n";
        textString += "Date and time field  is - "+callback.Record.GetDateTimeValue("date")+".\n";
        var data = callback.Record.GetDataValue("image");
        textString += "We fetched data field, amount of bytes is - "+data.Length+".\n";
        text.text = textString;
    } else {
        text.text = "We have an error at fetching this - "+recordID.RecordName+" record, error - " + callback.Description;
    }
});
```
as you see above to fetch record you need to use `ISN_CKDatabase.FetchRecordWithID(ISN_CKRecordID recordID, Action<ISN_CKResult> callback)` method. When the operation is done you get `callback`, and through it, you can get `Record` property, if `State` of this callback is `Success`. `Record` is of type `ISN_CKRecord` and it has methods to get data that you need, for example in the code shown above you can see how can we get `string`, `date`, and `data` type field from the record by theirs `key`.

## Delete records
As well as for fetching records to be able to delete some record, you need to have it's recordID, or you can create a new one if you know it's `RecordName`. 
You can remove some record like this
```
database.RemoveRecordByID(recordID, callback => {
    if (callback.State == SA.iOS.CloudKit.ISN_CKResultType.Success) {
        text.text = "We removed this record "+recordID.RecordName+" from DB";
    } else if (callback.State == SA.iOS.CloudKit.ISN_CKResultType.Error) {
        text.text = "We have an error at removing record - "+callback.Description;
    }
});
```
as you see above for deleting records you need to use `ISN_CKDatabase.RemoveRecordByID(ISN_CKRecordID recordID, Action<ISN_CKResult> callback)` method. When an operation is done you will get `callback`, through this `callback` you can check is operation was successful or not.

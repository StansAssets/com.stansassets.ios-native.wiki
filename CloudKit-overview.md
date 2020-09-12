Store structured app and user data in iCloud containers that can be shared by all users of your app.

## Overview
The CloudKit framework provides interfaces for moving data between your app and your iCloud containers. You use CloudKit to take your app’s existing data and store it in the cloud so that the user can access it on multiple devices. You can also store data in a public area where all users can access it.

## Using the CloudKit Framework
CloudKit is not a replacement for your app’s existing data objects. Instead, CloudKit provides complementary services for managing the transfer of data to and from iCloud servers. Because it provides minimal offline caching support, CloudKit relies on the presence of the network and optionally a valid iCloud account. (A valid iCloud account is required only when you want to save data that is specific to a single user.) Apps can always store data in a public area that is readable by all users.

Records are at the heart of all data transactions in CloudKit. A record is a dictionary of key-value pairs that represents the data you want to save. You can add new keys and values to records at any time, and you can create links between related records to organize your data. The ISN_CKRecord class defines the interfaces for managing the contents of records.

## Turn on CloudKit functionality.
In order to have access to CloudKit functionality, you need first to turn in on in plugin settings.
You need to find Stan's Assets in the menu, then go `Stan's Assets->iOS->Service` and in this tab

![serviceTab](https://lh3.googleusercontent.com/fife/ABSRlIoxpGcBEo1GyTnpUpRuwulg6yMVg8kypWiHPZwJViUkchI5aCHG3f2kTqcusnXdWKW-OKmtz0hpX99aP9vTECWhh4YINopAqZYM6jvdFY_3vDQpdxPt9DmlQQJb6VU_VEmL6TfrWszZuxHKwjHNhpWcRtFlvmgXXFpIf6osyGVIhTk-CTri_8gA-rHeNxcgLt4wZRIiENjfUpMpLcjp3QL0XlljGJUOBxHNJ69qVy33Rmz6YZXIIkJxYHYuHwLUFR_k9XZNivXKSP7uzav0lF0K2I8c0xhP9o3CDCE098emOYIFiypgwJJ63ei0KAdvRhQtI9aC3b-mxaWWRC_ujagl2nQop0YtjiQBioz7BLbeYsEwV4oD32HRF4O9uBGSIChVuxcI9be9UvVrLTw1t-5JeNVZsmo1ei4EXgQst15-Icma2X8JXnV_D3HCUfN3vQfqf0JCZH_VyLQspANZN6A2_20hDo0gzblE0fF_WtR_nzBqzmfiQuwMada599NxRHvEWT89HdD2BTz0m0YUM4q6rxqT5lyK71_ljWN_uLxW-6bRf531AQiI4sHdJUBx06WXXDrmfmdvFKqoUSPaiJiGSmtEiIhcI4YHp0OATmnqZYYGa8QCZ-TB0c8UZ2-MkXePanwLVcQI0vwWn7zbldhMMQRuFqUWcbamZ_KLSeC38ysw6_GZ00ltsge7xRu-RKKVPqXewO1zdXuZJSczR6YuGF8KSoK0GA=w2316-h1724-ft)

find CloudKit and turn it on. After this, you will get access to CloudKit functionality and CloudKit.framework will be added into your Xcode project after the build.
Now you can create and save, fetch, and delete your records from iCloud, about how to do it you can find [here](https://github.com/StansAssets/com.stansassets.ios-native/wiki/CloudKit-creating-records.) and [here](https://github.com/StansAssets/com.stansassets.ios-native/wiki/CouldKit---save,-fetch-and-delete-records.).

## Set up dashboard account.
With the CloudKit Dashboard, you’ll have a detailed view of your app’s server activity. Inspect data, maintain your database schema, measure user activity, bandwidth usage, and monitor trends over time so you can test and develop new features with confidence.
To have access to CloudKit Dashboard you need to add a dashboard container into your project. You can do it in unity project or in Xcode.

### Add dashboard container into the Unity project.
To do this you need to find Stan`s Assets in the menu

![menu](https://lh3.googleusercontent.com/fife/ABSRlIpdTEP4AvoLWYifkuXSGRtyl3TCWcgLD9nmyo-tB3DJrm04HaR1-4-mN2F4JpliSkT_BncVg5Gab-KV9kuED-pzOL0B1Os2wUMBtbaJNgM4L10eaEVDdCICJy9I_NEM07Y3YPRtj0DfT-wLJQfMhFm2lFJTWSQrrRjT687teYYjnFdEVX4zO6iE5ZgnMmXX9CXgmqaNDYH6tixPNQgOoC7JZCtXioGo_YtgV4NLCIPWIwXuWBMgum8Bc5k4YgPMu7mwlpoJoI1MNAZknEDPWftsVylAQEWDojDLxH9zT__C4RfHyfU5IszlEek-I5oqHppWhQ5QK3BHn-TtQDAu2bH4nsPr9ZEDbII5BUx_LDYZby4VPRxeTbWT1hJlyMG5WqCe0ziT3L-KhO6127VQNPyCxPNijSJGSArHvh6fdrE6LlEcb5EOFAO3SLTxTWuUzujfsHfDvj3FIY4ci-X_VOnEJV_o6Dc2rcEeZ045BAOLdqbyJf7LyoFZwAKtqP1rcnYsobIQeucl_4R5a384SCXURFG4UVJIS_9lX32nODRZDEJVCGExkvm9KmGsRazfDGgFsQYYfN0pYLY2F8x1J4xSu_pw91rXfoGKYqjZaCBL2OmAdQf4PxYxXPf-X2Uz5SEY6PGUXJsQUMU9QaFvf4kp0DoK6O77mJwjAeYSPGGL5SqeUJiFGgIlJm3i2MF1A68pwfXRQ5pSr0F2uhqFgRBsbksVvnyY7g=w3360-h1724-ft)

then go iOS->XCode->Compatibilities, there find the iCloud section

![iCloud](https://lh3.googleusercontent.com/fife/ABSRlIqTOlxlFKqyUSWgqT9uOlQxW-8Xf3zyx6BnCltHtTovqQPVRVZrj6UHbHLkvY-Ua1WS_yDWjxUfOw-bSHBDmaMhtg24G_uM85unsM65adyTQUoWwmVN6ipYVDcJ7Y8P90_3KpoNw8ak_I1GvM_k4h7kOfnF9AMkDzZbNaHaYDE61M4UP6K1aRYDqROx9IhrrMbymgEFBjQ764sMuIFgVk6arLhDSR2mTHbPQJVRPDNhQsoQX2d9fLJt1HGlbo_tbDau-8v2BQZw4wcQ8_O9WJdTOxDVUuaHDit4v4Ox4A9j7Y8Rb7pr9SG6N-HFYxs6UregLU5doMIE5XBBAL-BqK_H9zvVILpH3NYcrPXqmVDo_WKjOxdpA8A937Z73xsMG82Ec9CosY-EhtRwKp3ccOYslVgB53c4ljhmr3DEQyggFtVZvCXI_Qp_HNMz8w30-wZXvXgdX2kEtn_ediXi1KYZW_EPyZe4EXaAcSDGw3WBStUdBtHaUcellFkGwJCYDcR9u9xx1a0v17Hg-6lBr7YhsymDMFqMFF2NMafAa2o-S2aVsc0QLxQxz450Cyysms1P1hJ_EYOVjKv8hcZ1BlzLoEfjqKfqyHOvY4uArAvgfOXSuJcL0HPZnIHY7cFmY8SVeVjfnsVQMo45AVUAX1TDiT6XZFxtTumadAYGchQpk8bvN_dyHOdGOr6aL04D0YowVstJRrR0prDQdD7KwM60zAK05LvmHQ=w2316-h1724-ft)
and here turn it on, and add your dashboard container id into Custom Containers. After all this, it should be added to your XCode project automatically in post-processing.

### Add dashboard container into the Xcode project.
In the Xcode project, you need to go to Sign-in & Capabilities tab

![signintab](https://lh3.googleusercontent.com/fife/ABSRlIozcXKLohHROhOoMmvzrbRnZH6OqX9yuD11sixbMyPPoR0fG4Q6nOH4d37iRWrceWW8AuZG439mf0QG5hwS2epRzz4r2N85oWplEPm6GHbIu1M1j4f44xf6Nc3yVABgAowIXWr55wd31YMMjUHhY7W2jOKo9DRTYvkjeSey4Rx8hxEZkI5_RE8mzI0NdwHgIfRaIc6W8T8_W02ERheb5idbzAbcfv9PQ4D6NwC-FmiF5G3Ntl5hHLv2l9ilv-F_YKR7r7BXgaW0iv9jFbIO2L9hapItQnKCs5dLYmbzkeYKcQxPfXKe7jTn-4QMh_5n8aNJNzFb3n5aOJWNhFYPXZ8DyxkNxWkTB3ev_j_FPXUchZ5HhMj-MoFa9LihpPos32AKgURYvWpQB45t1mrzYbp9v3h65nVwFZhyM7l0YZL5qkhKRj43wQ3-B-GlnYMG3JDQVOI2ky0087a2UpMPKnZn78T5vZtkT_-7Y-n7QhovErOKKyi2rMq8xwyazC2mxalUnlS-hiZEif28nLOtc24drAxAa2IATwqpGM_tBOpG2Am0C7eFsJdSupIPG9VA1foqRbg3Zvuch5LnRhszGtgcB7CbROTmNqsioFQ2RdzZrpCaYlkklwqgCIvVFXACB7oJnPJMcekao54jJCK0xtWxEHjCQAYhpx0AS0uzmKcGbOLsuNLExzYp0wnrVMmKMgX1x5CuyIixrEx5kVpnIuL7kR03mRHd2Q=w3360-h1724-ft)

Then push `Capabilities` button, in a pop-up find and choose iCloud. After this, it will be added to your project

![iCloud](https://lh3.googleusercontent.com/fife/ABSRlIrHVH67TngQ7mp5Ioeg4GfC8LIJ2AnjgL-1IF4z458LJdN4qTtTJoEygxtHA98741XvatJ0gCnHUA0vd1VQUkyNDSQMZIxfa0p_yVgwKI2zCeRdxUX6l7hS9se1xm8Sz6niYasTwli_mMWGCvu5JPNNqbnNxwCL0qUbR-1kRIL6wYcUZojERDsCjWOpfFjvj01QMGsKzWuJ2PYsek2Mg2o1rPFCK1_SZReNmqUdHjOdf0KhiZ4z1dU0jOrGXsJR5yy175cni0ZecfqAPddL_E4Md-00ZQq7BCjgzB1sQ-zd_TxdVD-eiYugtKYqCQrJsEovaz5s1z_mDCumoHdlNDUyPmKZFA9q75MPpaGz3YDwJTzgy7jD0-RNWGL8g8OUURUE5nkTFmLKiSxWqBpEQJjz3432IgXFYjp0zhhmOvpIkCqXeUaf9vDyrwjI-H4hewD2DSe0PaSxZN41K7KqTSrtGOyNMzkT7o3y6fbZxMflQhin7gVD0LvdNWZHevdepSNFXS7Yet8QvoO3iGkoJXEfzpoEHTT_bt_3yZ7T9fpFU4oVd-GKVOW2l1HWPekDD_Sog_cduY43gxbMstGACRR5pba-hw87_9uncx5HBWLteP-C97vivKoc_wcP4FPYb3UiAWIT6xIUXeXyQPpb7XeFjCexh5JDKlOUmaREnuX5KNoZplh7Fb_AWcnCv6OsgdXM4yQIRSpJWaAQSaYdnE0-v09Sh67ajw=w2316-h1724-ft)

and here you need to turn on CloudKit and choose your container as shown above.
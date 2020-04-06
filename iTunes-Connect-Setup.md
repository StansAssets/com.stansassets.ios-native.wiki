First of all, you need to register In-App purchases for your application.

*   Sing into the [iTunesConnect](https://unionassets.com/redirect?url=https%3A%2F%2Fitunesconnect.apple.com)
*   Choose My Apps category
*   Open an app you want to create InApp products for (or create an app, if you haven't done it before)
*   Add products for your application under the **Features** tab as shown on a screenshot below:

![itunes](https://user-images.githubusercontent.com/63166821/78591147-a4252700-784b-11ea-8e94-faa0f8baa9eb.png)

Make sure that you have uploaded a screenshot for each in-app product, and all of them have **Ready to Submit** status. The Product ID column displays the id of your product. You will manage your products in code using these id's. But before you can test your products, you need to enable it for your app version.

*   Go back to the **App Stoe** tab.
*   Choose your current App version
*   Scroll down to the **In-App Purchases** menu
*   Enable In-App products for your app version, as showed on a screenshot bellow.

![itunes2](https://user-images.githubusercontent.com/63166821/78591141-a38c9080-784b-11ea-942d-9ee0177b5298.png)

### Adding test user

To be able to Test In-Apps, you have to create a sandbox user account and log out from your real account on your device. Go back to the iTunes Connect main page, and choose **Users and Roles** menu.

![itunes3](https://user-images.githubusercontent.com/63166821/78591151-a5eeea80-784b-11ea-92d4-a2388e14497f.png)

Add new sandbox text user under the Sandbox Testers tab and fill in all the requested data about your new sandbox tester.

![itunes4](https://user-images.githubusercontent.com/63166821/78591150-a5565400-784b-11ea-808d-be6c34ab0753.png)

Make sure that you sign out from your real account before testing in-apps on the device. To do that, open device setting, select iTunes & App Store, tab on your account and press Sign Out button.

**Warning:** Do not try to sign in as a test user. Use your test user id and pass when your game asks for it.

**Warning:** You MUST specify a valid email address on account creation to verify with apple. Otherwise, iCloud denies you access as the ubiquity identity token is always null. IAP though, for some reason, works just fine with an unverified address.

![itunes5](https://user-images.githubusercontent.com/63166821/78591148-a4bdbd80-784b-11ea-8132-9424fd24a7db.png)

Now, when you have finished iTunes Connect and Device Setup, you can go to the next article to find out how to implement your in-game purchases.
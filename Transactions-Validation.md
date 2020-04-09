You should verify purchase details that your app receives in before providing the user access to what they have purchased.

There are 2 ways how you can verify purchases made by a user.

### Verify a purchase on a device

If you cannot run your own server, you can still validate purchase details within your Android app.

To help ensure the integrity of the transaction information that is sent to your application, Google Play signs the JSON string that contains the response data for a purchase. Google Play uses the private key that is associated with your application in the Play Console to create this signature. The Play Console generates an RSA key pair for each application.

The **Android Native** already does this for you. And if client verification is failed we will send the purchase error.

**Note:** It's **highly recommended** to verify purchase details using a secure backend server that you trust. When a server isn’t an option, you can perform less-secure validation within your app.

### Verify a purchase on a server

y implementing purchase verification logic on a server, you can protect your app from attackers who try to reverse-engineer your APK file and disable its verification logic. To verify purchase details on a secure backend server, complete the following steps:

1.  From you app, send the purchase token and user account credential to your secure backend server. The secure backend server should associate the purchase with the user after verification has succeeded.

2.  After you get the token from the app:

    1.  Use the [Subscriptions and In-App Purchases](/redirect?url=https%3A%2F%2Fdeveloper.android.com%2Fgoogle%2Fplay%2Fdeveloper-api.html%23subscriptions_api_overview) portion of the Google Play Developer API to perform a GET request to retrieve the purchase details from Google Play ([`Purchases.products`](/redirect?url=https%3A%2F%2Fdevelopers.google.com%2Fandroid-publisher%2Fapi-ref%2Fpurchases%2Fproducts) for a one-time product purchase or[`Purchases.subscriptions`](/redirect?url=https%3A%2F%2Fdevelopers.google.com%2Fandroid-publisher%2Fapi-ref%2Fpurchases%2Fsubscriptions) for a subscription). The GET request includes the app package name, product ID, and a token (purchase token).

    2.  Google Play returns the purchase details.

    3.  The secure backend server verifies that the order ID is a unique value that doesn’t represent a previous purchase.

    4.  The secure backend server uses the user account credential received in step 1 to associate the purchase token with the user of the app instance where the purchase was made.

    5.  (optional) If you are validating a subscription and the subscription is being upgraded, downgraded, or the user has re-subscribed before the subscription has lapsed, check the `linkedPurchaseToken` field. The `linkedPurchaseToken` field in a [`Purchases.subscriptions`](/redirect?url=https%3A%2F%2Fdevelopers.google.com%2Fandroid-publisher%2Fapi-ref%2Fpurchases%2Fsubscriptions) resource contains the token of the previous, or “originating” purchase. For more about `linkedPurchaseToken`, refer to [`Purchases.subscriptions`](/redirect?url=https%3A%2F%2Fdevelopers.google.com%2Fandroid-publisher%2Fapi-ref%2Fpurchases%2Fsubscriptions)).

    6.  The in-app product is made available to the user.
To test your Android app for in-app billing, you need to log into your Google Play Developer Console. If you have not registered with Google as an app publisher, then you will, first of all, do that.

To create a new Google **Merchant Account**, go the _Settings_ menu option inside your [Developer console](/redirect?url=https%3A%2F%2Fplay.google.com%2Fapps%2Fpublish) page. Then select _Account details_ and scroll down to the bottom of the page. Click on _Create merchant account_ button. Follow the remaining instruction to finish up. Or you can manage your Merchant account at [Google Payment Centre](/redirect?url=https%3A%2F%2Fpayments.google.com%2Fpayments%2F) -> _Settings_.

To add in-app purchase products go to the _YOUR_APP_ > _Store presence_ > _In-app products_ menu. There are two type of in-app purchase products – _Managed product_ and _Subscription products_. We will focus on the _Managed Product_. Click on _Add new product_ button. Add the _title_ and _description_ of the product. Set a _price_ for the product. When you are done, make sure you click on the _Inactive_ button and activate this product.

![DeveloperConsoleSetup](https://user-images.githubusercontent.com/63166821/78918848-b4324600-7a99-11ea-8fc7-25f2afa5d56d.jpg)

Before you begin with API implementation, make sure that Android Native Vending API is enabled. See the screenshot below:

![DeveloperConsoleSetup2](https://user-images.githubusercontent.com/63166821/78918844-b3011900-7a99-11ea-9651-6b8b9e3ed10a.jpg)
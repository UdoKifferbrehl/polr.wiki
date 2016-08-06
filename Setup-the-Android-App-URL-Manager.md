
[URL Manager on Google Play](https://play.google.com/store/apps/details?id=com.kizitonwose.urlmanager)

The app does not natively support [Polr.me](https://polr.me/) but there's a workaround. I'll walk you through it now.

Firstly, go into the app settings. Then, click on "developer options". 
Turn on the "CUSTOM" switch, this should activate other fields. Then set it up like this.

Request method: GET

Returned data: plain text 

Endpoint URL: https://polr.me/publicapi.php?action=shorten&url=%long-url%


Make sure there are no spaces in the endpoint URL. Then save it and go back to the app's main page. Select "custom" in the drop-down for provider. You can also set it as your default option in the app settings if you want. 
Now you can enter any long URL in the box and it will be shortened with Polr.me. 
I've attached a screenshot of the app to show it works with [Polr.me](https://polr.me/). If you run into any problems while setting it up, please contact me.

[![URL Manager on Google Play][2]][1]

  [1]: https://play.google.com/store/apps/details?id=com.kizitonwose.urlmanager
  [2]: https://cloud.githubusercontent.com/assets/16610908/17457019/926c4f56-5bea-11e6-89da-d61185541fd0.png (URL Manager on Google Play)

![URL Manager by Kizito Nwose with Polr.me](https://cloud.githubusercontent.com/assets/16610908/17456701/523d71de-5be1-11e6-9586-e750826c6aa4.jpg)

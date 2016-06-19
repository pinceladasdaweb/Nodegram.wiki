# How to obtain a Instagram access token

- Go to [Instagram Developer page](https://www.instagram.com/developer/clients/manage/) and click on button: __Register a new client__.
- In the Details tab fill in the fields with your information.
- In the Security tab uncheck the field: __Disable implicit OAuth__.
- Fill the captcha and click on button: __Register__.
- Then take the Client ID your newly created app and set Valid URL redirect URIs and place the URL below in the following format:

```html
https://instagram.com/oauth/authorize/?client_id=YOUR_CLIENT_ID_HERE&redirect_uri=REDIRECT_URI_HERE&response_type=token
```

Go to the URL, follow the steps and instagram will return at the end of the URL specified your access token.
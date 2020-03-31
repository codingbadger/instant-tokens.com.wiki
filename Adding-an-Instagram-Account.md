Once you are logged in, click the `Authorise An Instragram Application` link in the top left:

![](https://github.com/codingbadger/instant-tokens.com/blob/master/wiki/AddingAnInstragramAccount/AuthLink.jpg)

You will be redirected to Instagram where you should log in under the account you want to authorise. You will then be presented with this screen. This allows the Instant-Tokens.com application access to your account.

![](https://github.com/codingbadger/instant-tokens.com/blob/master/wiki/AddingAnInstragramAccount/AllowInstagram.jpg)

Click `Authorise`. You will be redirected back to the Instant-Tokens.com site where the Authorisation will be processed and your initial Token will be generated.

![](https://github.com/codingbadger/instant-tokens.com/blob/master/wiki/AddingAnInstragramAccount/GeneratingTokens.jpg)

You will then be presented with your Instagram Authorisation.

![](https://github.com/codingbadger/instant-tokens.com/blob/master/wiki/AddingAnInstragramAccount/AuthorisedList.jpg)

The `Instant Token API Url` allows `GET` requests only and returns a JSON response in the form of:

`{ Token : "Your_Long_Lived_Instagram_Token" }`

This is the token that you should use to interact with the Instagram Basic Display API
# Unable to add Heroku account
(Documented in issue [#335](https://github.com/freeotp/freeotp-android/issues/335) by [boltronics](https://github.com/boltronics) on Jun 6, 2023)

I just attempted to log into an old Heroku account with the intent to ultimately terminate it to eliminate a small monthly charge, but instead, Heroku wouldn't let me sign in without first setting up 2FA. As if that wasn't inconvenient enough, attempting to scan the barcode with FreeOTP always resulted in a "Token is invalid! The token you are attempting to add is invalid. Please alert your token provider" error.

This is especially odd, as I have another Heroku account in FreeOTP already from years ago, and had no issues setting it up at that time. It seems that Heroku is recently mandating 2FA and at the same time breaking it, which seems like a good way to kill a business. 😅

Uploading a capture of the generated barcode to [https://www.qrcode-tiger.com/?type=url](https://www.qrcode-tiger.com/?type=url) produces a `otpauth://`-style URI like the one that follows, but I also got the error "Invalid url" shown immediately below it.

`otpauth://totp/Heroku:?issuer=Heroku&secret=1ABCDE2FGHIJKLMM3O4PQ56RSTU6VWZY&algorithm=SHA1&digits=6&period=30`

I then copied each field over to [https://stefansundin.github.io/2fa-qr/](https://stefansundin.github.io/2fa-qr/) and had that generate a barcode instead.

`otpauth://totp/Heroku?issuer=Heroku&secret=1ABCDE2FGHIJKLMM3O4PQ56RSTU6VWZY&algorithm=SHA1&digits=6&period=30`

Notice the additional `:` colon character trailing the tag in what Heroku is providing? [According to Google](https://github.com/google/google-authenticator/wiki/Key-Uri-Format), this is not permitted.

> label = accountname / issuer (“:” / “%3A”) *”%20” accountname

As spelled out in [RFC 5234](https://datatracker.ietf.org/doc/html/rfc5234#section-3.5), the ABNF string means that if "issuer" is not included in the label, it should have no ":", demonstrating that Heroku is clearly at fault.

Looking more closely, we can also assume that Heroku is meaning to set both _accountname_ and _issuer_, but is setting _issuer_ where _accountname_ should be, and omitting _accountname_ entirely... so it seems even more broken than Heroku just accidentally adding an extra character.

Scanning the "corrected" code generated via [https://stefansundin.github.io/2fa-qr/](https://stefansundin.github.io/2fa-qr/) worked fine and allowed me to successfully add Heroku to FreeOTP and complete the sign-in process.
Welcome to the schmuck-miser wiki!

News recorded in Eastern Time. Weekend/Evening project.

# 2021-12-15 01:38

Moved interval logic for timer out of the UI and into the saga. Forked into a channel to emit current seconds/milliseconds of each minute. Listen for actions to close the channel when timer is no longer needed. 3.33 runs at roughly 200 times per minute. Now we can watch the playback of the timer with redux dev tools!

```js
yield all([ // magical
    takeEvery(channel, onInterval),
    takeEvery(closeActions, closeChannel),
  ]);
```

# 2021-12-14 03:17

Update 2FA to display better between landscape and portrait mode, as well as large displays hiding QR code. OTP Secret can be copied to the clipboard with a click of a button. Integration is now supported for password managers (such as 1Password) to fill out one-time passwords.

# 2021-12-13 03:36

Continued working on 2FA. Setup QR code to render in theme colors applied to side. OTP has its own global state. Animated timer shows seconds remaining and a circular progress bar wrapped around it.

# 2021-12-12 01:12

Added ability to setup Two-Factor Authentication (2FA) tonight. I generated a Quick Response (QR) Code to scan into Google Authenticator. Since the secret within the QR code is part of the redux global state, it's not really a secret. I'm considering encrypting the data that's downloaded, but may only be able to encode it unless I can make use of certificates.

I may have to set it up sometime down the road to use external services to store and process cryptographic functionality. My intentions are to allow the app to run on its own without an internet connection and import/export the data in a secure way.
Welcome to the schmuck-miser wiki!

# 2021-12-14 03:17

Update 2FA to display better between landscape and portrait mode, as well as large displays hiding QR code. OTP Secret can be copied to the clipboard with a click of a button. Integration is now supported for password managers (such as 1Password) to fill out one-time passwords.

# 2021-12-13 03:36

Continued working on 2FA. Setup QR code to render in theme colors applied to side. OTP has its own global state. Animated timer shows seconds remaining and a circular progress bar wrapped around it.

# 2021-12-12 01:12

Added ability to setup Two-Factor Authentication (2FA) tonight. I generated a Quick Response (QR) Code to scan into Google Authenticator. Since the secret within the QR code is part of the redux global state, it's not really a secret. I'm considering encrypting the data that's downloaded, but may only be able to encode it unless I can make use of certificates.

I may have to set it up sometime down the road to use external services to store and process cryptographic functionality. My intentions are to allow the app to run on its own without an internet connection and import/export the data in a secure way.
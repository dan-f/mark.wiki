[Solid](https://solid.mit.edu/) (and consequently mark) currently uses [WebId-TLS](https://dvcs.w3.org/hg/WebID/raw-file/tip/spec/tls-respec.html) to log you in.  Browser support is temperamental, so if you're having trouble logging in you're not alone.

If you try to log in but are alerted that "you need a WebId-TLS certificate to log in," three things could have happened:

1) You're new to Solid and need a WebID.  [Go here](https://solid.github.io/solid-signup/) to get started.

2) You have a WebID profile and a client certificate but accidentally hit "cancel" or selected the wrong one.  Based on current browser implementations, you unfortunately have to restart the browser in order to retry with a different certificate.

3) You have a WebID profile and selected what you thought was the right certificate.  This means the certificate you selected was not listed in your WebID profile, which means something broke during signup or during authentication.  You should [chat with us](https://gitter.im/solid/chat) to help us fix your bug.

# oauth-relay

An https page Google can return a sign-in to, which forwards the browser to an app on the home network (Google refuses `http://192.168.x.x` redirect addresses). Used by a self-hosted Prism family dashboard to connect Google Photos from a phone or tablet.

It forwards only to private network addresses (localhost, 10.x, 172.16–31.x, 192.168.x, `.local`), read from the OAuth `state`. Nothing is stored; the authorization code is useless without the app's client secret.

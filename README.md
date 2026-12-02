# Zoom connect return page

Static OAuth return page for a locally-run Zoom Phone SMS app. Zoom no longer accepts `localhost`
redirect URLs, so Zoom redirects here (HTTPS) and this page forwards the one-time authorization
code to `http://localhost:<port>/oauth/callback` on the same computer. Nothing is stored or logged.
The code is useless without the app's Client Secret, which stays on the user's computer.

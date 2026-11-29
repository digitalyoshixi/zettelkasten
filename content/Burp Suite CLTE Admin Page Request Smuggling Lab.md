---
tags:
  - web
  - security
---
Forging the second request that has a different Host header.
- Server doesnt allow for duplicate host headers, so make the end a URL encoded form to make sure the request when sent again does not parsse the headers
![[Burp Suite CLTE Admin Page Request Smuggling Lab-20261129205538716.webp]]
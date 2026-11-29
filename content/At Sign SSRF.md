---
tags:
  - web
  - security
---
A [[Server Side Request Forgery|SSRF]] attack that uses an `@` to trick HTTP libraries into interpreting requests as specific tags.
```
GET @private-intranet/example HTTP/1.1
```
- Upstrea URL will be `http://backend-server@private-intranet/example` allowing access to private intranet with username `backend-server`

https://portswigger.net/research/cracking-the-lens-targeting-https-hidden-attack-surface
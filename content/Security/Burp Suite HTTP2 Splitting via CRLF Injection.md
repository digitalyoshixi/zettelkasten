---
tags:
  - web
  - security
---
# Attack
- You must setup a poisoned response that the victim consumes when trying to login so you can steal the login response with the valid cookie
- Front-end removes Transfer-Encoding headers and Content-Length headers so we must use [[Kettled HTTP Request]]
# Requests
Initial get request with no body, Also, could just not modify original request. we dont want a body here, we just want to one request that is interpreted as two requests. We can do this by abusing CRLFs.
![[Burp Suite HTTP2 Splitting via CRLF Injection-20261206065041662.webp]]
Inject the second request via HTTP header kettling
![[Burp Suite HTTP2 Splitting via CRLF Injection-20261206065125851.webp]]
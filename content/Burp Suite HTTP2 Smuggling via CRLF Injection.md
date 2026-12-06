---
tags:
  - web
  - security
---
# Attack
- Must bypass [[Transfer-Encoding]] restrictions by using [[Kettled HTTP Request]]
- Must reflect user input in the search field
- Must have your second poisoned request eat up a lot of content so that user's request is stored on the site
# Request
Initial request without kettling:
![[Burp Suite HTTP2 Smuggling via CRLF Injection-20261206063725715.webp]]
The request header Transfer-Encoding is smuggled through kettling:
![[Burp Suite HTTP2 Smuggling via CRLF Injection-20261206063653881.webp]]
Sent, then wait 15 mins for the victim to send something, consumes the 1000 content length
![[Burp Suite HTTP2 Smuggling via CRLF Injection-20261206063631093.webp]]
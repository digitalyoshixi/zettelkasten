---
tags:
  - web
  - security
---
Abusing reflected inputs to store things as comments, storing user request.
![[Burp Suite Request Smuggling to Capture User Requests-20261130024210044.webp]]
The victim periodically updates after POST requests, so just send this big request (so second request reaches content-length 920) over and over so that you can check, 200 means the second req was sent by victim, 302 means it was sent by yourself
![[Burp Suite Request Smuggling to Capture User Requests-20261130024233813.webp]]
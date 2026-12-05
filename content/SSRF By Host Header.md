---
tags:
  - web
  - security
---
An attack wherein internal hosts can be queried through the host header.
- Usually requires the actual host to be looked up from the HTTP route like 
```
GET https://0a8700f70474800685b99fb20000005d.web-security-academy.net/ HTTP/2
```
# Example
A 200 request indicates host header lookup was successful:
![[SSRF By Host Header-20261205064532902.webp]]
You can set the host header
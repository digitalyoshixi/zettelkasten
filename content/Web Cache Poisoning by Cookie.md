---
tags:
  - web
  - security
---
A [[Web Cache Poisoning]] attack where cookie data is used or supplied from user request headers/parameters. Example with language data used in cookie:
```
GET /blog/post.php?mobile=1 HTTP/1.1
Host: innocent-website.com
User-Agent: Mozilla/5.0 Firefox/57.0
Cookie: language=pl;
Connection: close
```
# Example
![[Web Cache Poisoning by Cookie-20261204033454597.webp]]
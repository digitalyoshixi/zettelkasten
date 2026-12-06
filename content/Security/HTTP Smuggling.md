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
# Tips
### CLTE
- Make sure the initial requests content length contains everything in its body
- Make sure the first transfer encoding chunk starts with 0, then `\r\n` and the payload after that is the second request to be sent
### TECL
- Make the initial request's content length the 4 (or 5) bytes representing the line of the first TE chunk length
- Make the first TE chunk the smuggled request, the body is the request body omitting the last \r\n 
- Make the last TE chunk size 0 with two \r\n 
# Attacks
- [[CRLF Injection CSRF Example]]
- [[HTTP Smuggling Content Length Transfer Encoding]]
- [[HTTP Smuggling Revealing Front End Header Rewrites]]
- [[HTTP Splitting]]
- [[HTTP Smuggling On-Site Redirect to Open Redirect]]
- [[Kettled HTTP Request]]
- [[Content Length 0 Desync]]
- [[Expect Header Desync Attack]]
# Labs
- [[Burp Suite CLTE Request Smuggling Lab]]
- [[Burp Suite TECL Request Smuggling Lab]]
- [[Burp Suite CLTE Admin Page Request Smuggling Lab]]
- [[Burp Suite TECL Admin Page Request Smuggling Lab]]
- [[Burp Suite Front End Rewrite Revealing Lab]]
- [[Burp Suite Request Smuggling to Capture User Requests]]
- [[Burp Suite H2CL Request Smuggling Lab]]
- [[Burp Suite H2TE Request Smuggling Lab]]
- [[Burp Suite HTTP2 Smuggling via CRLF Injection]]
- [[Burp Suite HTTP2 Splitting via CRLF Injection]]
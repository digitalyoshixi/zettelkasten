---
tags:
  - web
  - security
aliases:
  - HTTP Smuggling CRLF to Smuggle in Headers
---
A way to include extra headers in a HTTP request by using CRLF in http header values. created by [[James Kettle]].
- `\r\n` are added with `Shift+Return`
# Example
If a front-end strips specific headers like [[Transfer-Encoding]] it is possible to smuggle them in using a [[Kettled HTTP Request]].

Place a `\r\n` in the value of the header, and add your second header below.
![[HTTP Smuggling CRLF to Smuggle in Headers-20261206061736747.webp]]
The request will now be kettled
![[HTTP Smuggling CRLF to Smuggle in Headers-20261206061807685.webp]]
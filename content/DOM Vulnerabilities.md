---
tags:
  - web
  - security
---
Attacks against javascript interacting with the DOM to trigger alternative interactions.
# Testing
- Find source
- Find sink
# Sources
- `document.URL`
- `document.documentURI`
- `document.URLUnencoded`
- `document.baseURI`
- `location`
- `document.cookie`
- `document.referrer`
- `window.name`
- `history.pushState`
- `history.replaceState`
- `localStorage`
- `sessionStorage`
- `mozIndexedDB`
- `webkitIndexedDB`
- `msIndexedDB`
- `Database`
# Sinks
- [[XSS Sink]]
# Vulnerabilities
- [[Cross Site Scripting|XSS]]
- [[Open Redirect]]
- [[Cookie Manipulation]]
- [[Javascript Injection]]
- [[Document Domain Manipulation]]
- [[Websocket URL Poisoning]]
- [[Link Manipulation]]
- [[Web Message Manipulation]]
- [[Ajax Request Header Manipulation]]
- [[Local File Path Manipulation]]
- [[SQL Injection]] (Client side)
- [[Local Storage Manipulation]]
- [[XPath Injection]] (Client side)
- [[HTML Injection]]
- [[Denial of Service]]
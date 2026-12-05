---
tags:
  - web
  - security
---
# Non-Persistent/Reflective XSS
Non-persistent because it exploits sessions
- Website allows scripts to be ran in user input
- Attacker emails a modified link to a user
### Example:
A site has a user input field that returns a paragraph tag with the input inside it. If a user inputs javascript. it can be arbitrarily ran.
![[Cross Site Scripting-20250208013518414.webp|499]]
### Example2:
```
https://site.com/search?q=
```
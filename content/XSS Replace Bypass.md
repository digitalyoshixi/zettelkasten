---
tags:
  - web
  - security
---
In cases where they are using:
- `html.replace('<', '&lt;')`
- `html.replace('>', '&gt;')`
This only filters the first occurance.
```
<><img src='x' onerror=alert(1)>
```
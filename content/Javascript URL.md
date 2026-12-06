---
tags:
  - web
  - security
---
Often called when document.href is set to something. Allows execution of arbitrary javascript when naviagated to.
```js
document.href = javascript:print()
```
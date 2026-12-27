---
tags:
  - programming
  - javascript
---
A [[JSON|Javascript Object]] that proxies all changes/modifications of another object.
Often used to:
- Log property access
- Validate changes
- Format changes
- Sanitize inputs
# Example
```javascript
const target = {
  message1: "hello",
  message2: "everyone",
};

const handler1 = {};

const proxy1 = new Proxy(target, handler1);
```
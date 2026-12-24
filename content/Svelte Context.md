---
tags:
  - programming
  - web
  - svelte
---
A way to share data between [[Svelte Component]]
```js
setContext("fruit", "banana")

const fruit = getContext("fruit")
```
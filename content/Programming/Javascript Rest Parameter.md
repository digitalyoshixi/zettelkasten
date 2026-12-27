---
tags:
  - programming
  - javascript
---
A feature that allows javascript functions to have an indefinite number of parameters.

```javascript
function sum(...argumentlist) {
	for (const arg of theArgs) {
		console.log(arg)
	}
}
```
---
tags:
  - web
  - security
---
Can be abused if [[XSS Source]]
# List
- https://github.com/Sivnerof/Sources-And-Sinks-Cheatsheet
# eval Sink
```javascript
eval(alert(1))
```
# innerHTML Sink
```javascript
document.getElementById('tt').innerHTML = `<div><img onerror='alert(1)' src='x'/></div>`;
```
# script.src Sink
```js
script.src = data:text/javascript,alert(1)
```
# child_process.execSync()
Acts similar to `eval()`
```

```

```html
<svg><animate onbegin=alert(1) attributeName=x dur=1s>
```
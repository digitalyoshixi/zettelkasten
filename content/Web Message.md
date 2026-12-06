---
tags:
  - web
  - security
---
A way to setup cross-origin communication between window objects:
- Pop-up windows
- IFrame windows
# Send to Other WIndow
```js
window.parent.postMessage(data, targetOrigin)
```

```js
iframe.contentWindow.postMessage(data, targetOrigin)
```
- targetOrigin should be set to the origin you trust, if not then set it to `*` (can be abused in [[Web Message Manipulation]])
### Example
```js
window.parent.postMessage("hello", "mytrustedparentsite.com")
```
# Listener to Receive Messages
```
window.addEventListener("message", event => {
	console.log(event);
})
```
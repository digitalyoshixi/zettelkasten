---
tags:
  - web
---
Embedding a different site into your own site
```html
<iframe id="myframe" src=”https://othersite” width=”600" height=”400"> ... </iframe>
```
# Getting Reference and sending [[Web Message]]
```js
const iframe = document.getElementById("myframe");
const button = document.getElementById("mybutton");

button.addEventListener("onclick", iframe.contentWindow.postMessage("HELLO", "https://child-domain.com"))
```
# Getting Reference Sending [[Web Message]] on Load
```html
<iframe src="https://YOUR-LAB-ID.web-security-academy.net/" onload="this.contentWindow.postMessage('<img src=1 onerror=print()>','*')">
```
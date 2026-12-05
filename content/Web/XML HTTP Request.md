---
tags:
  - web
  - javascript
aliases:
  - XHR
---
A [[Rest API|HTTP Request]] that allows retrieving data without webpage refresh.
Can be used to retrieve any data, not just [[eXtensive Markup Language|XML]]
# Code
```js
var req = new XMLHttpRequest();
req.onload = reqListener;
req.open('get','https://site.com/path',true);
req.withCredentials = true;
req.send();

function reqListener() {
	console.log(this.responseText);
};
```
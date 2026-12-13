---
tags:
  - web
  - react
---
A [[Module Bundler]] tool to bundle stray assets into one which can be cached by the client.
# Usage
You need to let [[npm]] run webpack
```bash
npx webpack 
```
Or make a script for it in [[package.json]]
```json
{
  "name": "frontend",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "build": "webpack"
  },
  "author": "",
  "license": "ISC",
  "description": "",
  "dependencies": {
    "lodash": "^4.18.1"
  },
  "devDependencies": {
    "webpack": "^5.113.0",
    "webpack-cli": "^7.3.3"
  }
}
```
# Configuration
`webpack.config.js`

```js
const path = require('path');

module.exports = {
	entry : {
		main: './src/index.js'
	},
	output : {
		filename : "out.js",
		path : path.resolve(__dirname, 'dist')
	}
}
```
- Entry contains a [[JSON]] of entrypoint javascript files to bundle
- Output contains filename and path
# Concepts
- [[Webpack HTML and CSS Bundling Configuration]]
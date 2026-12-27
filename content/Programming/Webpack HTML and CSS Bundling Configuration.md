---
tags:
  - web
  - programming
  - javascript
---
```js
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

module.exports = {
  mode: "development",
	entry : {
		main: './src/index.js'
	},
	output : {
		filename : "[name].bundle.js",
		path : path.resolve(__dirname, 'dist'),
        clean: true
	},
    module: {
        rules: [
          {
            test: /\.css$/i,
            use: [MiniCssExtractPlugin.loader, 'css-loader'],
          },
        ],
    },
    plugins: [
        new HtmlWebpackPlugin({
          template: './src/index.html',
          filename: 'index.html',
        }),
        new MiniCssExtractPlugin({
          filename: '[name].css',
        }),
      ],
}
```
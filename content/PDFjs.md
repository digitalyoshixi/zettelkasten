---
tags:
  - programming
  - web
---
A javascript library to render [[Portable Document Format|PDFs]]
# Installation
```
npm i pdfjs-dist
```
# Documentation
- https://mozilla.github.io/pdf.js/api/
# Boilerplate
```js
import * as pdfjsLib from 'pdfjs-dist/legacy/webpack.mjs';

function render_pdf() {
    console.log(state.doc.text.join('\n'))
    fetch("/generate-pdf", {
        method : "POST",
        headers : {
            "Content-Type" : "application/json"
        },
        body : JSON.stringify({
            "latex" : state.doc.text.join('\n')
        })
    }).then(response => response.blob()).then(result => {
        const url = URL.createObjectURL(result);
        console.log(url);
        var loadingTask = pdfjsLib.getDocument({ url: url });
        console.log(loadingTask);
        loadingTask.promise.then(function(pdf) {
            console.log("PDF:");
            console.log(pdf);
            pdf.getPage(1).then(function(page) {
                console.log("PAGE:");
                console.log(page);
                var scale = 1.5;
                var viewport = page.getViewport({ scale: scale, });
                // Support HiDPI-screens.
                var outputScale = window.devicePixelRatio || 1;
                
                var canvas = document.getElementById("pdf-canvas");
                var context = canvas.getContext("2d");
                
                canvas.width = Math.floor(viewport.width * outputScale);
                canvas.height = Math.floor(viewport.height * outputScale);
                canvas.style.width = Math.floor(viewport.width) + "px";
                canvas.style.height =  Math.floor(viewport.height) + "px";
                
                var transform = outputScale !== 1
                  ? [outputScale, 0, 0, outputScale, 0, 0]
                  : null;
                
                var renderContext = {
                  canvasContext: context,
                  transform: transform,
                  viewport: viewport
                };
                console.log("we are going to render context");
                page.render(renderContext);

              }).catch(error => console.log(error));
          }).catch(error => console.log(error));
    });
}
```

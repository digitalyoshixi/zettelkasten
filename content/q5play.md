---
tags:
  - web
  - programming
---
# Installation
```
npm install q5play
```
# Boilerplate
```js
import './style.css';
import 'q5';
import 'q5play';

function rem(value) {
    const rootFontSize = parseFloat(
        getComputedStyle(document.documentElement).fontSize
    );
    return value * rootFontSize;
}

const q = await Q5.WebGPU();

const canvas = await q.createCanvas(q.windowWidth, q.windowHeight);
canvas.classList.add('centered-canvas');

// world data
q.world.gravity.y = 5;

// sprites
const cursorSprite = new q.Sprite(0, 0, 10);
cursorSprite.physics = 'kinematic'; 
cursorSprite.diameter = 20;
cursorSprite.visible = false;


const sprite = new q.Sprite();
sprite.diameter = 50;
sprite.color = '#99ff11';
sprite.collides(cursorSprite, () => {
    console.log("TOUCHED");
})

let floor = new q.Sprite();
floor.w = q.windowWidth;
floor.physics=STATIC;
floor.y=windowHeight/2;

let roof = new q.Sprite();
roof.w = q.windowWidth;
roof.physics=STATIC;
roof.y=-windowHeight/2;

let leftwall = new q.Sprite();
leftwall.h = q.windowHeight;
leftwall.physics=STATIC;
leftwall.x=-windowWidth/2

let rightwall = new q.Sprite();
rightwall.h = q.windowHeight;
rightwall.physics=STATIC;
rightwall.x=windowWidth/2

q.update = () => {
    cursorSprite.moveTowards(q.mouse, 1);
    q.clear();
}

q.windowResized = () => {
    console.log("RESIZES");
    q.resizeCanvas(q.windowWidth, q.windowHeight);
    q.camera.x = 0;
    q.camera.y = 0;
    floor.w = q.windowWidth;
    floor.y=windowHeight/2;
};
```
With CSS:
```css
html, body {
    padding: 0;
    margin: 0;
    overflow: hidden;
}
.app {
    background-color: green;
    width: 100vw;
    height: 100vh;
    margin: 0;
    display: flex;
}

.centered-canvas {
    position: absolute;
    transform: translate(0%, -100%);
    overflow: hidden;
    touch-action: none;
}

canvas {
    display: block;
}
```
---
tags:
  - programming
---
A physics library
```
npm i @dimforge/rapier2d
```
# Boilerplate
```
import './style.css';
import RAPIER from '@dimforge/rapier2d-simd-compat';
import * as PIXI from 'pixi.js';
import { Viewport } from 'pixi-viewport';

async function main() {
    await RAPIER.init();

    const world = new RAPIER.World({ x: 0, y: -9.81 });

    // World objects
    world.createCollider(RAPIER.ColliderDesc.cuboid(10, 0.5));
    const body = world.createRigidBody(
        RAPIER.RigidBodyDesc.dynamic().setTranslation(0, 8).setRotation(0.4)
    );
    world.createCollider(RAPIER.ColliderDesc.ball(0.8), body);


    // Renderer
    const renderer = await PIXI.autoDetectRenderer({
        prefernece: ['webgl', 'webgpu'],
        backgroundAlpha: 0,
        antialias: true,
        width: window.innerWidth,
        height: window.innerHeight,
    });
    document.body.appendChild(renderer.canvas);

    const scene = new PIXI.Container();
    const viewport = new Viewport({
        screenWidth: window.innerWidth,
        screenHeight: window.innerHeight,
        events: renderer.events,
    });
    //viewport.drag().pinch().wheel().decelerate();
    viewport.setZoom(30, true);
    viewport.moveCenter(0, -4);
    scene.addChild(viewport);

    const lines = new PIXI.Graphics();
    viewport.addChild(lines);

    const tmpColor = new PIXI.Color();

    const cursorBody = world.createRigidBody(
        RAPIER.RigidBodyDesc.kinematicPositionBased()
    );
    const cursorCollider = world.createCollider(
        RAPIER.ColliderDesc.ball(0.4).setEnabled(false), // radius in world units
        cursorBody
    );
    
    let pointer = null;
    
    function getCursorPosition() {
        const rect = renderer.canvas.getBoundingClientRect();
        const p = viewport.toWorld(pointer.x - rect.left, pointer.y - rect.top);
        return { x: p.x, y: -p.y }; // Pixi Y is down, Rapier Y is up
    }
    
    renderer.canvas.addEventListener('pointermove', e => {
        pointer = { x: e.clientX, y: e.clientY };
    
        if (!cursorCollider.isEnabled()) {
            const pos = getCursorPosition();
            cursorBody.setTranslation(pos, true);
            cursorBody.setNextKinematicTranslation(pos);
            cursorCollider.setEnabled(true);
        }
    });
    
    function disableCursor() {
        pointer = null;
        cursorCollider.setEnabled(false);
    }
    
    renderer.canvas.addEventListener('pointerleave', disableCursor);
    renderer.canvas.addEventListener('pointercancel', disableCursor);


    function render() {
        const { vertices, colors } = world.debugRender();
        lines.clear();
    
        for (let i = 0; i < vertices.length / 4; i++) {
            const c = i * 8;
            const color = tmpColor.setValue([colors[c], colors[c + 1], colors[c + 2]]).toNumber();
    
            lines
                .moveTo(vertices[i * 4], -vertices[i * 4 + 1])
                .lineTo(vertices[i * 4 + 2], -vertices[i * 4 + 3])
                .stroke({ color, alpha: colors[c + 3], pixelLine: true });
        }
        renderer.render(scene);
    }

    const ticker = new PIXI.Ticker();
    let accumulator = 0;
    ticker.add(() => {
        accumulator += Math.min(ticker.elapsedMS / 1000, 0.1);
        while (accumulator >= world.timestep) {
            if (pointer) cursorBody.setNextKinematicTranslation(getCursorPosition());
            world.step();
            accumulator -= world.timestep;
        }
        viewport.update(ticker.elapsedMS);
        render();
    });
    ticker.start();


    // Listeners
    window.addEventListener('resize', () => {
        renderer.resize(window.innerWidth, window.innerHeight);
        viewport.resize(window.innerWidth, window.innerHeight);
    });
}

main().catch(console.error);
```
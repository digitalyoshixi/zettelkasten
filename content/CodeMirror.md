---
tags:
  - javascript
  - web
  - programming
---
A code editor javascript library. It is a [[ES6]] module so it should be used with [[Module Bundler]]
# Boilerplate
```js
import {EditorState} from "@codemirror/state"
import {EditorView, keymap} from "@codemirror/view"
import {defaultKeymap} from "@codemirror/commands"

let state = EditorState.create({
  doc: "console.log(hello world)",
  extensions: [keymap.of(defaultKeymap)]
})

let view = new EditorView({
  state: state,
  parent: document.getElementById("editor")
})

console.log(state.doc)
```
# Concepts
- [[CodeMirror State]]
- [[CodeMirror Transaction]]
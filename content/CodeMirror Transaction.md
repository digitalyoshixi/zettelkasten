---
tags:
  - programming
  - javascript
---
A way to edit the [[CodeMirror State]]. As the view updates itself automatically, these things must be dispatched so changes can be queued up.
```js
// (Assume view is an EditorView instance holding the document "123".)
let transaction = view.state.update({changes: {from: 0, insert: "0"}})
console.log(transaction.state.doc.toString()) // "0123"
// At this point the view still shows the old state.
view.dispatch(transaction)
```
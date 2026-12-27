---
tags:
  - programming
  - svelte
  - web
---
A svelte rune that `console.log`'s all state changes (deeply tracks nested lists and [[JSON|Javascript Object]] too).
```js
<script>
	let count = $state(0);
	let message = $state('hello');

	$inspect(count, message); // will console.log when `count` or `message` change
</script>

<button onclick={() => count++}>Increment</button>
<input bind:value={message} />

```
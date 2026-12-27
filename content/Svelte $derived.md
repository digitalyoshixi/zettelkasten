---
tags:
  - programming
  - svelte
  - web
---
A expression that updates from a [[Svelte $state]] value
```svelte
<script>
	let count = $state(0);
	let doubled = $derived(() => {return count * 2});
</script>

<button onclick={() => count++}>
	{doubled}
</button>

<p>{count} doubled is {doubled}</p>
```
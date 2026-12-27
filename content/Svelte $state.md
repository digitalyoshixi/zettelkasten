---
tags:
  - programming
  - svelte
  - web
---
Allows for creating [[Reactive State]]
```svelte
<script>
	let count = $state(0);
</script>

<button onclick={() => count++}>
	clicks : {count}
</button>
```

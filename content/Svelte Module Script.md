---
tags:
  - programming
  - web
---
A [[Svelte Component]] can be re-used in other components if you export things in as a module script.
```svelte
<script module>
	export function my_exported_function() {
		return 20;
	}
</script>

<script>
	total += 1;
	console.log(`instantiated ${total} times`);
</script>
```
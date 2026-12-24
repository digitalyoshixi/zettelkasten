---
tags:
  - programming
  - web
  - svelte
---
A way to export fields of a [[Svelte Component]].
Use `export` to export variables/functions as props

In `Counter.svelte`:
```svelte
<script lang="ts">
	export let name: string;
</script>

<h1>Hello {name}</h1>
```

In parent:
```svelte
<Counter {'daniel'} />
```
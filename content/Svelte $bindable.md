---
tags:
  - programming
  - svelte
  - web
---
A attribute on [[Svelte $props|Svelte Properties]] that allows the child component to modify the property passed in.
```svelte
<script>
	let { value = $bindable(), ...props } = $props();
</script>

<input bind:value={value} {...props} />

<style>
	input {
		font-family: 'Comic Sans MS';
		color: deeppink;
	}
</style>
```
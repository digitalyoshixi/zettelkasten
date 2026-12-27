---
tags:
  - programming
  - web
  - svelte
aliases:
  - Svelte Properties
---
Allows referencing of passed properties to a [[Svelte Component]]
- Passed in properties can't be modified unless they are [[Svelte $bindable]]
# Passing
```svelte
<script>
	import MyComponent from './MyComponent.svelte';
</script>

<MyComponent adjective="cool" />
```
# Handling
```svelte
<script>
	let props = $props();
</script>

<p>this component is {props.adjective}</p>
```
### [[Javascript Destructuring]]
```js
<script>
	let { adjective } = $props();
</script>

<p>this component is {adjective}</p>
```
### [[Javascript Rest Parameter]]
```js
let { a, b, c, ...others } = $props();
```

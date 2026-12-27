---
tags:
  - programming
  - svelte
  - web
---
A [[Svelte Template]] used as a reusable chunk of markdown.

```svelte
{#snippet snippet_name(param1, param2, ...)}
	// logic	
{/snippet}
```
# Example
```svelte
{#snippet figure(image)}
	<figure>
		<img src={image.src} alt={image.caption} width={image.width} height={image.height} />
		<figcaption>{image.caption}</figcaption>
	</figure>
{/snippet}
```
# Exporting Snippets
```svelte
<script module>
	export { add };
</script>

{#snippet add(a, b)}
	{a} + {b} = {a + b}
{/snippet}
```
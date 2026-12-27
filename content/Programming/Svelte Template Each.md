---
tags:
  - programming
  - web
  - svelte
aliases:
  - Svelte Template For Loop
---
[[For Loops]] for [[Svelte Template]]
```svelte
{#each images as image}
	{#if image.href}
		<a href={image.href}></a>
	{/if}
{/each}
```
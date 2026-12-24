---
tags:
  - programming
  - web
  - svelte
---
A templating language for [[Svelte Component]].
```svelte
{#if count > 0}
	<p> Nice work!</p>
{/if}

{#each ['a','b','c'] as character}
	<p> Hello {character}</p>
{/each}
```
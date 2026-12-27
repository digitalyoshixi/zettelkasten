---
tags:
  - programming
  - svelte
  - web
---
Re-usable parent component that wraps around the `+page.svelte` component in the same directory.
```
/src/routes
- +layout.svelte
- +page.svelte
```
Turns into:
```
<Layout>
	<PageContent/>
</Layout>
```
# Boilerplate
```svelte
<script>
	let { children } = $props();
</script>

<nav>
	<a href="/">home</a>
	<a href="/about">about</a>
</nav>

{@render children()}
```
# Nested Layouts
```
/src/routes
- +layout.svelte
- +page.svelte
- /about
-- +layout.svelte
-- +page.svelte
```
Turns into:
```
<RootLayout>
	<Layout>
		<PageContent/>
	</Layout>
</RootLayout>
```
---
tags:
  - programming
  - svelte
  - web
---
A tool to integrate [[NodeJS]] with [[Svelte]] to create apps with routing logic.
# Router Structure
```bash
/routes
- /api
-- +server.ts
- /about
-- +page.svelte
- /login
-- +page.svelte
- /posts[slug]
-- +page.svelte
-- +page.ts
- +page.svelte
- +layout.svelte
- +page.ts
- +layout.ts
```
- `+page.svelte` is the actual svelte page
- `+page.ts` contains load functions with shared data passed to the svelte page. Can fetch data before page load. Accessible with the `$page.data` [[Svelte Store]]
- `+layout.svelte` are re-usable parent components that wrap around `+page.svelte` in all child directories
- `+layout.ts` contains load functions with shared data passed to the layout
- `+server.ts` contains api definitions
# Concepts
- [[Sveltekit Layout]]
---
tags:
  - programming
  - web
  - svelte
---
```svelte
<script>

	import {writable} from 'svelte/store';
	const user = writable();
	
</script>

{$user.icon} // subscribe to this value, will change value on user.icon change
```
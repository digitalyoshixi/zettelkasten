---
tags:
  - programming
  - svelte
  - web
---
Allows for creating [[Reactive State]]
```svelte
<script>
	let count = $state(0);
</script>

<button onclick={() => count++}>
	clicks : {count}
</button>
```


Cannot proxy [[Javascript Class]], you must set state for each of the individual attributes instead.
```javascript
class Todo {
	done = $state(false);

	constructor(text) {
		this.text = $state(text);
	}

	reset() {
		this.text = '';
		this.done = false;
	}
}
```
# Passing State into Functions
You can't pass them directly, you must send functions that access the values directly
```js
/**
 * @param {() => number} getA
 * @param {() => number} getB
 */
function add(getA, getB) {
	return () => getA() + getB();
}

let a = $state(1);
let b = $state(2);
let total = add(() => a, () => b);
console.log(total()); // 3

a = 3;
b = 4;
console.log(total()); // 7
```
# Passing State Across Modules
Export getters/setters to the state
```js
let count = $state(0);

export function getCount() {
	return count;
}

export function increment() {
	count += 1;
}
```
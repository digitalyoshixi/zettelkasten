---
tags:
  - programming
  - javascript
---
A [[Finite State Automata|State Machine]] library for [[JavaScript]]
# Installation
```
npm i @zag-js/svelte
```
# Usage (ReactJS)
Making a two-button counter
![[Zag-20261227030346599.webp|528]]
![[Zag-20261227030232738.webp]]
```js
import { createMachine } from "@zag-js/core";

type State = {
	value : "idle" | "pressed" | "spinning";
}

type Context = {
	value : number;
};

const stepper = createMachine<Context, State>({
	id : "stepper",
	
	context: {
		value : 0
	},
	states : {
		idle : {
			on : {
				POINTERDOWN :{}
			}
		},
		pressed : {
			after : {
				100 : {}
			},
			on : {
				POINTERUP : {}
			}
		},
		spinning : {
			on : {
				POINTERLEAVE :{},
				POINTERUP :{}
			}
		}
	}
})

```
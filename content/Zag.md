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
# Example (Core)
Making a two-button counter
![[Zag-20261227030346599.webp|528]]
![[Zag-20261227030855054.webp]]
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
				POINTERDOWN :{ 
					target : "pressed", 
					actions : "updateValue"
				}
			}
		},
		pressed : {
			after : {
				100 : { target : "spinning"}
			},
			on : {
				POINTERUP : { target : "idle"}
			}
		},
		spinning : {
			every : {
				500 : {"spinValue"}
			}
			on : {
				POINTERLEAVE :{ target : "idle"},
				POINTERUP :{target : "idle"}
			}
		}
	}
},
{
	actions : {
		updateValue(context) {
			console.log(context.value); // same context at start
			context.value++;
		},
		spinValue(context) {}
	}
})


export default function App() {
	const [state, dispatch] = useMachine(stepper);
	
	return (
		<div className="App">
			<button onPointerDown={() => dispatch("POINTERDOWN")} onPointerUp={() => dispatch("POINTERUP")} onPointerLeave={() => dispatch("POINTERLEAVE")}>
			 - 
			</button>
			<span>
				{state.context.value}
			</span>
			<button onClick={onDecrement}>
			 + 
			</button>
	)
}

```


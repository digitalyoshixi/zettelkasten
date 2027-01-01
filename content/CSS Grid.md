---
tags:
  - web
---
# Vertical Grid
```css
.container {
  display: grid;
  /* Define 3 rows; items will stack 3 high before starting a new column */
  grid-template-rows: repeat(3, 100px);
  grid-auto-flow: column;
  gap: 1rem;
  align-content: start;
}
```
# Horizontal Grid
```css
.container {
	display : grid;
	grid-auto-flow: column;        
	grid-auto-columns: 250px; 
	gap: 1rem;
	overflow-x: auto;
}
```
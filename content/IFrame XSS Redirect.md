---
tags:
  - web
  - security
---
# IFrame XSS with Fragment Identifier
- If you want to redirect and also include [[Fragment Identifier]] as well.
```js
<iframe src="https://yoursite/#" onload="this.src+='stuff-after-fragment'"></iframe>
```
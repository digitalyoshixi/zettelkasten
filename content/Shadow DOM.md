---
tags:
  - web
  - javascript
  - programming
---
Components part of the [[Document Object Model|DOM]] that can't be referenced by:
- [[Cascading Style Sheet|CSS]]
- [[JavaScript]]
![[Shadow DOM-20261227015958058.webp]]
Also allows for custom data in:
- [[innerHTML]]
# Example
```js
<div>
  <p>This is content outside the Shadow DOM, thus "Light DOM".</p>
  <my-element></my-element>
</div>

<script>
    // Create a new custom element
    class MyElement extends HTMLElement {
      constructor() {
        super();

        // Create a Shadow DOM for this custom element
        const shadow = this.attachShadow({ mode: 'open' });

        // Create a paragraph inside the Shadow DOM
        const paragraph = document.createElement('p');
        paragraph.textContent = 'This is content inside the Shadow DOM.';

        // Append the paragraph to the Shadow DOM
        shadow.appendChild(paragraph);
      }
    }

    // Define our custom element
    customElements.define('my-element', MyElement);
  </script>
```
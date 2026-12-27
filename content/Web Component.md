---
tags:
  - programming
  - svelte
  - web
---
![[Web Component-20261227014952873.webp]]
Standard browser APIs that allow for development of custom [[HTML Tags]] usually with their own:
- HTML layout
- CSS
- Javascript
As well providing as interoperability in:
- Properties
- Effects
- Shared state
Abuses the [[Shadow DOM]] to define custom [[innerHTML]] and slots
# Example
```html
 <my-card>
    <!-- Content placed inside the slots -->
    <h2 slot="title">Card Title</h2>
    <p slot="content">This is the content of the card.</p>
  </my-card>

  <script>
    class MyCard extends HTMLElement {
      constructor() {
        super();

        // Create a Shadow DOM for this custom element
        const shadow = this.attachShadow({ mode: 'open' });

        // Create a container for the card content
        const cardContainer = document.createElement('div');

        // Create slots for title and content place hr between them
        cardContainer.innerHTML = `
          <slot name="title"></slot>
          <hr>
          <slot name="content"></slot>
        `;

        // Append the card container to the Shadow DOM
        shadow.appendChild(cardContainer);
      }
    }

    customElements.define('my-card', MyCard);
  </script>

```

# Resources
- https://utilitybend.com/blog/getting-into-web-components-an-intro/
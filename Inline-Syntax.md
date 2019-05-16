EZWC offers the ability to add the code inline or via imports. This page has an example of a file with inlined syntax.

```html
<template>
  <h1>I'm an ezwc web component file!</h1>
  <p>Look at my content!</p>
  <p>
    My greeting is:
    <span class="greeting"></span>
  </p>
</template>

<script selector="my-component">
class MyComponent extends HTMLElement {
  constructor() {
    super();
    this._greeting = this.shadowRoot.querySelector('.greeting');
  }

  static get observedAttributes() {
    return [ 'greeting' ];
  }

  attributeChangedCallback(name, oldValue, newValue) {
    switch (name) {
      case 'greeting':
        this._greeting.innerText = newValue;
      break;
    }
  }

  set greeting(newValue) {
    this.setAttribute('greeting', newValue);
  }

  get greeting() {
    return this.getAttribute('greeting');
  }
}
</script>

<style>
:host {
  background-color: #F2F2F2;
  display: block;
}

.greeting {
  font-weight: bold;
}
</style>
```
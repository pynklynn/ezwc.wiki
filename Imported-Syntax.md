EZWC offers the ability to add the code inline or via imports. This page has an example of a file with import syntax.

When using the watch option, in order for changes to be picked up in the imported files, they must be same name as the `.ezwc` file (including the `.ezwc` extension) with the file format extension appended to the end. For example, a pug template file for a component named `my-component.ezwc` will be named `my-component.ezwc.pug`. When the watch is triggered for the imported file, it's matching `.ezwc` component file (and any other imports within it) will be transpiled.

```html
<template src="my-component.ezwc.html"></template>
<script src="my-component.ezwc.js" selector="my-component"></script>
<style src="my-component.ezwc.css"></style>
```

The import and inline syntax can be mixed and matched:

```html
<template>
  <h1>I'm a simple component!</h1>
</template>

<script selector="mixed-syntax">
class MixedSyntax extends HTMLElement {
  constructor() {
    super();
  }
}
</script>

<style lang="scss" src="mixed-syntax.ezwc.scss"></style>
```
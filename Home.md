Easily convert web components written similar to Vue single file components into native web components.

## About ezwc

Web components are the future of front-end web development. Luckily, the future is (mostly) now!

Web components are a great technology to have built into standards. They enable easy creation of a single, re-usable unit of code that doesn't require any libraries to run‡.

That being said, they may not always be the prettiest to write. [Vue](https://vuejs.org/) offers the ability to create a [single file component](https://vuejs.org/v2/guide/single-file-components.html) split into three, easy to read and write sections. The ezwc (short for easy web components) format is inspired by the Vue single file component design and tailored for native web components.

Essentially, a .ezwc file goes in and a usable ES2015+ .js file containing your web component comes out!

## Commands

EZWC CLI comes with different commands:

- [Default usage](https://github.com/pynklynn/ezwc/wiki/Default-Usage)
- [`generate`/`g`](https://github.com/pynklynn/ezwc/wiki/Generate-Command)
- [`new`/`n`](https://github.com/pynklynn/ezwc/wiki/New-command)

## Syntax

The EZWC format has some simple syntax and style requirements that need to be observed.

The basic structure of a file is an HTML file containing two required and one optional HTML tag:

```html
<template>
  <!-- template code -->
</template>

<script selector="example-component">
  // component code
</script>

<style>
  /* component styles */
</style>
```

The `<template`> and `<script>` tags are required. The `<style>` tag is optional if the component does not require styling. The code can be inlined inside of each tag or it can be imported by adding the `src` attribute to the tag. Inline and imported styles can be mixed and matched between the tags (ex: template and script are inlined by styles are in an imported file) but one or the other must be picked for each tag (if styles are inlined and there is a `src` attribute, the inlined styles will be ignored). If using imports, the imported code will be inlined into the exported JavaScript file.

The `selector` attribute is required on the `<script>` tag. The value should be kebab-case and have at least one dash. The selector is used in the transpile process to tell the browser to use that value as the name of the tag for the new component.

### More on syntax

- [Example inline syntax](https://github.com/pynklynn/ezwc/wiki/Inline-Syntax)
- [Example imported syntax](https://github.com/pynklynn/ezwc/wiki/Imported-Syntax)
- [Notes about the script block](https://github.com/pynklynn/ezwc/wiki/The-Script-Block)

## Other

- [Style preprocessors, Typescript, and template engines](https://github.com/pynklynn/ezwc/wiki/Style-preprocessors,-Typescript,-and-template-engines)
- [Config file](https://github.com/pynklynn/ezwc/wiki/Config-file)
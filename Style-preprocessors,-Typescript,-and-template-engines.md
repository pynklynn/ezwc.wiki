EZWC support some style preprocessors, Typescript, and template engines.

## Style preprocessor support

EZWC supports some style preprocessors. In order to use the preprocessor (both for inline and imported files), add the `lang` attribute to your style tag:

```html
<!-- inline --->
<style lang="scss">
  ...
</style>

<!-- imported -->
<style lang="scss" src="my-component.ezwc.scss"></style>
```

Currently supported preprocessors:

* Sass (scss format only due to node-sass support) - `lang="scss"`

## Typescript support

EZWC supports writing the script code in Typescript. In order to use Typescript (both for inline and imported files), add the `lang` attribute to your script tag with the value of either `ts` or `typescript`.

```html
<!-- inline -->
<script lang="ts">
  // TS Code
</script>

<!-- imported -->
<script lang="typescript" src="my-component.ezwc.ts"></script>
```

## Template engine support

EZWC supports some template engines. In order to use the template engine (both for inline and imported files), add the `lang` attribute to your template tag:

```html
<!-- inline -->
<template lang="lit">
  <!-- template code -->
</template>

<!-- imported -->
<template lang="pug" src="my-component.ezwc.pug"></template>
```

Currently supported template engines:

* Lit HTML - `lang="lit"` or `lang="lit-html"`
* Pug - `lang="pug"`
* Handlebars - `lang="hbs"` or `lang="handlebars"`
* EJS - `lang="ejs"`

When using a template engine, the engine import statement will automatically be output at the top of the output component script. Ensure that the consuming application has the appropriate engine added to its `package.json` file and that the build tool chain is capable of supporting the engine.
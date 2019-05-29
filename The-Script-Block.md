There are a few simple requirements for the script block in order for the transpiler to work properly:

* The `customElement.define()` code is automatically generated for you - it uses the `selector` attribute and parses the classname from the code
    * Currently, if this included in your script block, it will be in the output code twice and likely cause a run time error in the browser
* The JavaScript code should be ES2015+ class format so that the transpiler can determine the class use when generating the `customElement.define()` code
    * At the moment, the class must also extend the HTMLElement class but there are plans to make this optional and added automatically if missing or able to extend child classes of HTMLElement instead
* The transpiler will automatically attach the shadow DOM to the component so this should not be in the script
    * It is possible to not use a shadow DOM by adding the `no-shadow` attribute to the `<script>` tag or using the `--no-shadow-root` to the generator
* The first render is called from the `connectedCallback()` event hook
    * If the method already exists in the component, it will be prepended with the `this.render(this);` call
    * `this.render(this);` can be called at other times but should not be called from the constructor if not using the shadow root
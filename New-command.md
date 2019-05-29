The new command is used to generate a new EZWC-based project. Running the command will ask the user several questions in order to configure the project. By default, the router option is set to true.

When set to use the router, the command will do the following after all questions are answered:

* Create directories for the project
* Generate a router file
* Generate a test component
* Generate a home view
* Generate a components file for importing components
* Generate a base stylesheet for the application
* Generate a main file for managing imports
* Generate an index.html file
* Generate a webpack.config.js file
* Initialize the NPM project and install modules
* Build the project so that it is runnable immediately

If you choose not to use a router, only the following tasks will be completed:

* Create directories for the project
* Create the `.ezwc.config.js` file
* Initialize the NPM project and install modules
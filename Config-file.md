If the `--config` flag is not passed in, the tool will look for the file `.ezwc.config.js` in the directory that the command is being run from and use it if it exists. All of the flags (both long and short form without dashes) for the default and all commands (except for config) are available in the config file. If a flag is present in the config file and passed in at run time, the flag passed in at run time will be used.

Command defaults can be stored in the config file as a child object of the main definition.

Example config file:

```js
module.exports = {
  in: './path/to/input',
  out: 'dist',
  watch: true,
  generate: {
    styles: 'scss',
    template: 'lit',
    ts: true,
    dir: 'src',
    importStyles: true,
    force: true
  }
};
```
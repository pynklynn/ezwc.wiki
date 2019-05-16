When passing in no actions to the CLI, it will be used to transpile a `.ezwc` file to a `.js` file.

## CLI Options

`--in, -i` - (required) Path to input .ezwc file or directory to search for .ezwc files in and it's subdirectories

`--out, -o` - (optional) Path to output .js file - If this isn't supplied, the output will be the same path and filename as the input file with a .js extension. This also takes a path which will generate a file with a generated name in the specified path.

`--watch, -w` - (optional) Watch for file changes from the input file/directory

`--config, -c` - (optional) Path to config file (if not using the standard file and location)
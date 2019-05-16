The `generate` command (`g` for short) is used to generate a new `.ezwc` file.

* Selectors will be normalized to kebab-case (ex: HelloWorld becomes hello-world and hello---world becomes hello-world)
* Selectors should contain a dash in the name after normalization - the generator will exit if this is not the case
* If creating the selector in a sub-directory under the output directory, it can be passed as part of the selector name (ex: `ezwc g navigation/nav-link -d src` will create component `nav-link.ezwc` in `src/navigation/`)

## CLI Options

`--styles, -s` - (optional) style preprocessor - will use CSS if not included, must pass in name of preprocessor

`--template, -t` - (optional) template engine - will use HTML if not included, must pass in name of engine after

`--ts, -T` - (optional) use Typescript for the script - will use JavaScript if not included

`--dir, -d` - (optional) directory to write the component in

`--import-styles` - (optional) create the styles as an import, will use input style type to generate appropriate file

`--import-template` - (optional) create the template as an import, will use input template type to generate appropriate file

`--import-script` - (optional) create the script as an import, will use input script type to generate appropriate file

`--import-all` - (optional) create the all files as an import - overrides the other import flags, will use inputs to generate appropriate files

`--force, -f` - (optional) overwrite existing files when generating new component files

`--no-shadow-root` - (optional) don't include the shadow DOM
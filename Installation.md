`arithmexp` is distributed as a Packagist Library and a [Poggit Virion](https://poggit.github.io/support/virion.html).
For installation using composer, run:
```
composer require muqsit/arithmexp
```

To use `arithmexp` as a virion for development, download the latest `.phar` build from [poggit](https://poggit.pmmp.io/ci/Muqsit/arithmexp) and place it in your `virions/` folder. Make sure to download the [devirion](https://github.com/poggit/devirion) plugin if you haven't already.
```
pmmp_folder
|-- plugins
|   `-- devirion.phar
|-- virions
|   `-- arithmexp_dev-#.phar
```

To use `arithmexp` as a virion for production, edit your plugin's `.poggit.yml` file by adding the following:
```diff
projects:
  MyPluginName:
    path: ""
+   libs:
+     - src: muqsit/arithmexp/Parser
+       version: ^0.1.29
```
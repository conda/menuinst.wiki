Use the build scripts in the conda recipe to copy the json menu files into the `%PREFIX%/Menu` folder when building conda packages using `conda build`.

Example `bld.bat`:

```bat
if not exist %PREFIX%\Menu mkdir %PREFIX%\Menu
copy %RECIPE_DIR%\menu-windows.json %PREFIX%\Menu
copy %RECIPE_DIR%\app.ico %PREFIX%\Menu
python setup.py install
if errorlevel 1 exit 1
```

Example `build.sh`

```shell
#!/bin/bash
mkdir -p %PREFIX%/Menu
cp %RECIPE_DIR%/menu-linux.json %PREFIX%/Menu
cp %RECIPE_DIR%/app.svg %PREFIX%/Menu
$PYTHON setup.py install || exit 1
```

Presumably, the `build.sh` script also needs to handle OSX menus which needs a different json file? Would you test for say `%OSX_ARCH%`?
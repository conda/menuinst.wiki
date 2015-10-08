## Windows

```json
{
    "menu_name": "World",
    "menu_items": 
        [
            {
                "script": "${PREFIX}/some command.exe",
                "scriptargument": "string of args",
                "workdir": "${PREFIX}",
                "icon": "${MENU_DIR}/app.ico",
                "desktop": true,
                "quicklaunch": true
            },
            {
                "pywscript": "${PYTHON_SCRIPTS}/helloworld_ui-script.py"
            },
            {
                "pyscript": "${PYTHON_SCRIPTS}/helloworld-script.py"
            },
            {
                "webbrowser": "https://hello.com"
            }
        ]
}
```

Available variables include

 - `${PREFIX}`: Python environment prefix
 - `${PYTHON_SCRIPTS}`: Scripts folder in Python environment
 - `${MENU_DIR}`: Folder with menu config files
 - `${PERSONALDIR}`: Not sure
 - `${USERPROFILE}`: User's home folder

## Linux

TODO

## OSX

TODO
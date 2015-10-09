## Windows

```javascript
{
    "menu_name": "World",
    "menu_items": 
        [
            {
                "script": "${PREFIX}/some command.exe",
                "scriptargument": "string of args",
                // The following options can be applied to any shortcut type:
                "workdir": "${PREFIX}",
                "icon": "${MENU_DIR}/app.ico",
                "desktop": true,  // Also create desktop shortcut
                "quicklaunch": true  // Also create "Quick Launch" bar shortcut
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
 - `${PYTHON_SCRIPTS}`: Scripts folder in Python environment, `${PREFIX}/Scripts`
 - `${MENU_DIR}`: Folder for menu config and icon files, `${PREFIX}/Menu`
 - `${PERSONALDIR}`: Not sure
 - `${USERPROFILE}`: User's home folder

## Linux

```json
{
    "menu_name": "World",
    "menu_items": 
        [
            {
                "id":,
                "name": "Hello World",
                "cmd": ["/usr/bin/helloworld", "arg1", "..", "argn"]
            },
            {
                "id":,
                "name": "Hello World",
                "cmd": ["{{FILEBROWSER}}", "~/HelloWorld.txt"]
            },
            {
                "id":,
                "name": "Hello World",
                "cmd": ["{{WEBBROWSER}}", "https://hello.com"]
            },
        ]
}
```
It seems that the Linux version is lacking some features compared with the Windows version. There don't seem to be any variables available. So how does one make shortcuts for entry points in a particular environment/prefix?

## OSX

TODO
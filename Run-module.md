### Run module

Here is how to create your first module and run it.

* Add a new file to modules directory: `mymodule.js`

* Put a skeleton there:

    `window.SJ.module('mymodule', function(sj) { return {`

        start : function() {

            alert('Hello World!');

        }

    `}; });`

* Edit settings.json

    `{"modules" : {`

            "mymodule" : "APP_NAME/modules/mymodule"

    `}}`
    

* It is your first module - but it doesn't do anything, let's run it on start. Add following section to your json:
    
    `    "init" : {`

            "module" : "mymodule",
            "action" : "start"

    `     }`
    

And your first module should start on the start.

Here is whole settings.json (for better view):

`{
    "configuration": {
        "scenes" : {
            "scope" : "APP",
            "file" : "scenes"
        }
    },
    "modules" : {
        "mymodule" : "APP_NAME/modules/mymodule"
    },
    "init" : {
        "module" : "mymodule",
        "action" : "start"
    }
}`

### Run module

Here is how to create your first module and run it.

* Add new file to modules directory: `mymodule.js`

* Put a skeleton there:

    `window.SJ.module('mymodule', function(sj) {`

        `alert('Hello World!');`

    `});`

* Edit settings.json

    `{`

        `"modules" : {`

            `"test" : "APP_NAME/modules/mymodule"`

         `}`

    `}`

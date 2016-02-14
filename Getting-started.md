### Getting Started

Here is how to run an app:

* Clone a repository to your location:

`git clone https://github.com/jagusiak/sj.js`

* Create new app structure:

`python sj.py new`

It will create a new directory called 'app'. If you want to create an app with a different name, or another, you can use an additional parameter specifing the name: `python sj.py new differentName`

* Create a html file to run an app, here is a skeleton:

`
<!DOCTYPE html>
<html>
    <head>
        <title>SJ</title>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
    </head>
    <body>
        <div id="sj-canvas" style="width:400px;height: 400px; border: 1px solid black; margin: 10px auto 0 auto;position: relative;overflow: hidden;cursor:none"></div>
        <script src="sj.js" ></script>
        <script>SJ.init();</script>
    </body>
</html>
`

If you created an app with other name, you should use a following line: `<script>SJ.init('yourAppName');</script>`

* Run the html file on your browser

You may face a problem when you are not running a file from server - but stright from a disk. You need to run a browser with enabled option to allow a file access files (for instance, chrome run with option --allow-file-access-from-files allows to do that).
If you are unable to do that - please see minification section. Minification allows to overcome this problem.


This is a first app. It is not impressive - but we will work on that!

### Structure

Your new app have a certain structure, which is as follows:
`/yourAppName/`

`---/config/`

`------/canvas.json`

`------/sound.json`

`------/texture.json`

`---/modules/`

`---/settings.json`


**config/**

All config files are stored in this location. There are three of them on start (they are described in further parts of wiki) but you can add your own file (json).

**modules/**

This is location for your code. It should be devided into modules - it is easier to maintain that way.

**settings.json**

This is the main configuration of app - there are stored all information which are needed to manage an app, like list of config files, start module and etc ...
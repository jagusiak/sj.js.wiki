### Merging

Current project structure may be fine to work with, but it is not efficient regarding browsers download process.

sj.js allows to merge all files into one - hence that browser will not need to load all different js and json files.

To do that, please run command:

`python sj.py merge`

- it will create file sj-app-m.js - it contains all files merged into into one. File can be also mnified by any other tool - sj.py script doesn't minifies file.

After creating file - you should update your html file and load sj-app-m.js instead  sj.js.

Note - if you created app with diferent name - you should use command with additional parameter:

`python sj.py merge yourAppName`

and update html file accordingly (file will be calles sj-yourAppName-m.js)
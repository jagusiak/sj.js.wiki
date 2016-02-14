### Canvas setup

All the fun begins with settting up the canvas. 
Cavnas is the HTML blok element where an animation/game content will be displayed.

**HTML file**

In getting started, we showed skeleton file with canvas html element.
It was:

`<div id="sj-canvas" style="width:400px;height: 400px; border: 1px solid black; margin: 10px auto 0 auto;position: relative;overflow: hidden;cursor:none"></div>`

Let's analyze it:

* id="sj-canvas" - identifies the canvas element, by defulat it should be named 'sj-canvas' - but it can be changed,

* style: width, height - size of the canvas - these values determiens size of canvas,

* style: position: relative - it must be setuped when html4 render is used

* style: overflow: hidden - it must be setuped when html4 render, otherwise objects will be seen "out of the box"

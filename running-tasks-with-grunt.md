## Introduction

Grunt is a javascript task runner. What this means is that it can do all sorts of handy stuff, such as compiling css and minifying javascript. You can view Grunt as a Swiss army knife for the command line.


## Various commands

`grunt`

Run grunt development


`grunt development`

['bower', 'copy', 'bower_concat', 'modernizr', 'jshint', 'documentWritify:dev', 'sass:dev', 'autoprefixer:dev']

1. Runs bower install, so all the depencies defined in bower.json are installed
2. Copies over Modernizr and jQuery if used, since these are standalone files
3. Concatenates all other bower depencies to one libs.js file
4. Runs modernizr task to automatically determine which tests are necessary, writes resulting file to dev build folder
5. Runs jshint to validate javascript
6. Creates a file which writes all javascript files to the DOM dynamically so the html doesn't need updating when depencies are added
7. Runs sass compilation
8. Runs autoprefixer to add vender prefixes where necessary


`grunt production`

['clean:prod', 'bower', 'copy', 'bower_concat', 'modernizr', 'jshint', 'uglify:prod', 'removelogging', 'sass:prod', 'autoprefixer:prod', 'cssmin:prod', 'imagemin:compress', 'tinypng:compress']

1. Cleans out js and css build folders so no legacy files are left behind
2. Runs bower install, depencies should already be installed during development, but make sure just in case
3. Copies over Modernizr and jQuery if used, since these are standalone files
4. Concatenates all other bower depencies to one libs.js file
5. Runs modernizr task to automatically determine which tests are necessary, writes resulting file to dev build folder
6. Runs jshint to validate javascript
7. Minify javscript and concatenate libs.js with main.js
8. Remove all console and alert instances
9. Runs sass compilation
10. Runs autoprefixer to add vender prefixes where necessary
11. Minify css
12. Compress jpg and gif images used for css
13. Compress png images used for css

* May produce a warning when jQuery is not used, this is expected behaviour and safe to ignore


`grunt icons`

Generate an icon font as well as selectors for usage


`grunt images`

Compresses images, see steps 11 and 12 of Grunt production
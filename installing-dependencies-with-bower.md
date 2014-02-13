## Introduction

Javascript dependencies are installed through [Bower](https://github.com/bower/bower) into a bower_components folder in the root of the project. No manual handling of installed dependencies is necessary, everything is automated within Grunt.

## Installation

Install Bower on your system globally:
`npm install -g bower`

The -g flag installs Bower to the node_modules folder in your home directory. This prevents you from having to install it for every project.

## Basic usage

`bower install jquery --save-dev`

The --save-dev part is important. This makes sure that the dependency reference is added to bower.json. When a coworker runs bower install, Bower looks in this file to see what it needs to install.

You can also install specific versions. If we need to support IE8 with jQuery for instance, jQuery 2 won't work. Instead, we can install an earlier version like so:

`bower install jquery#1.11 --save-dev`

When a dependency is no longer needed, you can uninstall it through the following command:

`bower uninstall jquery --save-dev`

Note that you don't need to supply a version number when uninstalling.

## Notes

Bower is only used for installing and uninstalling dependencies, the rest of the Bower workflow is managed by Grunt.
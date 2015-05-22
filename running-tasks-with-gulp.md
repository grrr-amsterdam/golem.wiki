## Introduction

Gulp is a javascript task runner. What this means is that it can do all sorts of handy stuff, such as compiling css and minifying JavaScript. You can view Gulp as a Swiss army knife for the command line.

Before you can run Gulp, so have to have `node_modules/.bin` in the $PATH of your profile. The default shell on OSX is bash, in which case you need to edit `~/.bash_profile` and add the following line:

```export PATH=node_modules/.bin:$PATH```

_Note: gulp can only be run from the root directory of a project._

## Various commands

`gulp`

Run `gulp --e=development`


`gulp --e=[ENVIRONMENT]`

Run gulp for `development|staging|production`. Make sure you pick the right environment for the build you need, because this changes stuff like the CDN that is used, and whether or not the css and JavaScript are minified.

`gulp watch`

This command watches your files and uses Browser Sync to serve the site. When you save something in your editor, it automatically refreshes the page or live injects your styles.

An advantage of this method is that it allows you to access the site from a different device, by browsing to the IP address of your computer, followed by the port Browser Sync uses. For example: `http://192.168.1.31:3000`.
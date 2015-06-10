# Golem CLI basics

First things first: it's a good idea to set the `g` alias to the Golem script:

```bash
alias g='php ~/Sites/golem/scripts/golem\.php'
```

(assuming that's the path where you've installed Golem)

The first time you start up Golem it will ask you for some system variables. Just answer honestly and it'll all work out.

You can now execute various Golem commands.

## Available commands

### Admin

Adds administrator records.

```bash
# create new admin record, interactively
g admin add

# make existing user admin, interactively
g admin make
```

### Build

Build a project. The repo needs to exist, either at Bitbucket or Github.

```bash
g build project_name
```

### Cache

```bash
# clear all cache
g cache clear

# clear cache for a couple of models
g cache clear Model_Tag Model_BlogPost

# display which cache engine is in use
g cache info
```

### Cdn

Distribute assets to the configured CDN.

```bash
g cdn distribute

# only to staging
g cdn distribute --to=staging

# only base.css
g cdn distribute base.css

# modified in the last 7 days
g cdn distribute --since="7 days ago"

# without date restriction
g cdn distribute --since=forever
```

See also [Distributing Assets](https://github.com/grrr-amsterdam/golem/wiki/distributing-assets)

### Checkout

Checkout an existing project. (`checkout` is a poor choice stemming from SVN days)  
This command will also setup your local permissions, create necessary folders and make sure `git flow` is set up.

```bash
g checkout project_name
```

### Cluster

Run jobs on a cluster of servers.  
Mainly called from cron.

```
g cluster run
```

### Config

Read configuration values:

```bash
g config get cdn.domain
```

### Content

Syncs content (uploads and database content) from one environment to another.
*note*: does not generate scaled images, so run `g image generateScaled` afterwards.

```bash
g content sync production staging

# only uploads
g content sync production development --skip=db

# only database
g content sync production development --skip=uploads
```

### Cron

This command is not in Golem or Garp, but exists on the app-side of things.  
From the scaffold it will contain a `daily`, `hourly` and `frequently` method. Corresponding cron jobs will be installed on the server calling these methods.  
You can add your own time-based actions in here, and most notably this runs scheduled jobs on the server cluster, from the `frequently` method.

Wanna test without waiting for cron?

```bash
g cron frequently
g cron hourly
g cron daily
```

### Db

```bash
# Show database info
g db info table_name

# Replace a string, across all tables and columns
g db replace old_value new_value
```

### Elastic search

```bash
g elasticsearch prepare
```

### Env

Sets up the environment. Notably inserts snippets.  
This is called by capistrano after deploying.

```bash
g env setup
```

It has an `_init` method you can override in a custom `App_Cli_Command_Env` subclass to execute your own actions.

### Feature

Wrapper around `git flow`.
Start, finish, track or publish a feature branch.

```bash
g feature start fiddlestick
g feature publish
g feature track harmen-fiddlestick
g feature finish
```

### Figlet

Indispensable tool for generating figlets:

```bash
$ g figlet display Garp Rules
  _____      ___      ____
 /  ___||   / _ \\   |  _ \\    ____
| // __    / //\ \\  | |_| ||  |    \\
| \\_\ || |  ___  || | .  //   | [] ||
 \____//  |_||  |_|| |_|\_\\   |  __//
  `---`   `-`   `-`  `-` --`   |_|`-`
                               `-`
  ____     _    _     __       _____      _____
 |  _ \\  | || | ||  | ||     |  ___||   / ___//
 | |_| || | || | ||  | ||     | ||__     \___ \\
 | .  //  | \\_/ ||  | ||__   | ||__     /    //
 |_|\_\\   \____//   |____//  |_____||  /____//
 `-` --`    `---`    `----`   `-----`  `-----`

```
 
### Folders

Create required folders that might be ignored by git.   
(internally called by `g checkout` and `g build`)

```bash
g folders createRequired
```

### Git

Setup your git configuration for a project. Turns fileMode off.  
(internally called by `g checkout` and `g build`)

```bash
g git setup
```

### Hotfix

Wrapper around `git flow`.
Work with hotfix branches.

```bash
g hotfix start
g hotfix finish
```

### Image

Generates scaled images.

```bash
g image generateScaled 
g image generateScaled --template=medium_square
g image generateScaled --filename=picture.png
g image generateScaled --overwrite
```

### Log

Cleans log files.

```bash
g log clean
g log clean --threshold="1 week ago"
```

### Open

Open the project in your browser.

```bash
g open
g open --e=production
```

### Permissions

Set permissions on folders that need 'em.  
(internally called by `g checkout` and `g build`)

```bash
g permissions set
```

### Release

Wrapper around `git flow`.
Start, finish, track or publish a release branch.

```bash
g release start
g release publish
g release track v1.2.0
g release finish
```

### S3

Shortcuts for the AWS cli tool.
This uses the configured S3 credentials and stores them as a profile on your computer. It'll prefill the bucketname where possible.

```bash
g s3 ls media/images/
g s3 mb my_bucket_name
g s3 setCors
g s3 setWebsiteConfiguration
g s3 rm public/css/style.css
```

### Ses

Use the Amazon Ses API.

```bash
g ses verify info@grrr.nl
g ses delete info@grrr.nl
g ses listAddresses
g ses quota
g ses stats
```

### Shell

Open an interactive PHP shell.   
Is context-aware, so you can use your project's models and stuff.

```bash
$ g shell
Welcome to the Garp interactive shell.
Use Ctrl-C to quit.
> $userModel = new Model_User();
> $userModel->fetchAll();
array (
  0 =>
  array (
    'first_name' => 'Henk',
    'id' => '1',
    ...
  ),
  ...
```

### Slack

```bash
g slack send "Hello world"
```

### Slugs

Generate slugs. Handy for when a `Sluggable` behavior is added to an existing table.

```bash
g slugs generate model_name
```

### Snippet

Create snippets.

```bash
# Use snippets.ini
g snippet create 

g snippet create --file=another.ini
g snippet create --overwrite

# Create a snippet interactively
# (note that this only creates a database record. It will not update snippets.ini)
g snippet create -i 
```

### Spawn

Generate models.

```bash
g spawn
g spawn --only=files
g spawn --only=db
g spawn --only=php
g spawn --only=js
g spawn --showJsBaseModel=Event
```

### Ssh

Open an ssh connection to a server.

```bash
g ssh staging
g ssh production
```

### Test

Run unit tests.

```bash
g test
g test --module=garp
g test --module=default
g test --module=default --group=Controllers
```

### Update

Updates Golem.

```bash
g update
```

### Vhost

Creates a vhost for the project.

```bash
g vhost add
```

Note that _most_ commands provide help when called without params.

## Quiet mode

You can silence Golem (for instance when you run Golem within another process on the commandline) using the `quiet` flag:

```bash
g cache clear --quiet
```

This'll mute all output **except for errors**.
Note that the quiet flag is in beta! It will silence `Garp_Cli::lineOut()`, but some commands sneakily produce output without using the `Garp_Cli::lineOut()` method and will therefore not be silenced. 
These might be refactored in the future.
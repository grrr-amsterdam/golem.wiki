# Golem CLI basics

First things first: it's a good idea to set the `g` alias to the Golem script:

```bash
alias g='php ~/Sites/golem/scripts/golem\.php'
```

(assuming that's the path where you've installed Golem)

The first time you start up Golem it will ask you for some system variables. Just answer honestly and it'll all work out.

You can now execute various Golem commands like this:

```bash
g cache clear
g snippet create
g admin add
```

## Available commands

### Build

Build a project. The repo needs to exist, either at Bitbucket or Github.

```bash
g build project_name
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

### Checkout

Checkout an existing project. (`checkout` is a poor choice stemming from SVN days)  
This command will also setup your local permissions, create necessary folders and make sure `git flow` is set up.

```bash
g checkout project_name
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

### Feature

Wrapper around `git flow`.
Start, finish, track or publish a feature branch.

```bash
g feature start fiddlestick
g feature publish
g feature track harmen-fiddlestick
g feature finish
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

### Ssh

Open an ssh connection to a server.

```bash
g ssh staging
g ssh production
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
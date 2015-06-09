# Golem CLI basics

First things first: it's a good idea to set the `g` alias to the Golem script:

```
alias g='php ~/Sites/golem/scripts/golem\.php'
```

(assuming that's the path where you've installed Golem)

The first time you start up Golem it will ask you for some system variables. Just answer honestly and it'll all work out.

You can now execute various Golem commands like this:

```
g cache clear
g snippet create
g admin add
```

## Available commands

### Aws

```
g aws
```

### Build

```
g build <projectname>
```

### Cdn

```
g cdn distribute
```

### Checkout

```
g checkout <project-name>
```

### Config

Read configuration values:

```
g config get cdn.domain
```

### Content

Sync content (uploads and database content) from one environment to another.

```
g content sync production staging
```

### Feature

Start, finish, track or publish a feature branch.

```
g feature start fiddlestick
g feature publish
g feature track harmen-fiddlestick
g feature finish
```

### Folders

Create required folders that might be ignored by git. (internally called by `g checkout` and `g build`)

```
g folders createRequired
```

### Git

Setup your git configuration for a project. (internally called by `g checkout` and `g build`)

```
g git setup
```

### Hotfix

Work with hotfix branches.

```
g hotfix start
g hotfix finish
```

### Open

Open the project in your browser.

```
g open
g open --e=production
```

### Permissions

Set permissions on folders that need 'em. (internally called by `g checkout` and `g build`)

```
g permissions set
```

### Release
Work with release branches.

```
g release start
g release publish
g release track v1.2.0
g release finish
```

### S3

Shortcuts for the AWS cli tool.

```
g s3 ls media/images/
g s3 mb <my-bucket-name>
g s3 setCors
g s3 setWebsiteConfiguration
g s3 rm public/css/style.css
```

### Shell

Open an interactive PHP shell.   
Is context-aware, so you can use your project's models and stuff.

```
$ g shell
Welcome to the Garp interactive shell.
Use Ctrl-C to quit.
> $userModel = new Model_User();
> $userModel->fetchAll();
array (
  0 =>
  array (
    'first_name' => 'Rolf',
    'id' => '17',
    ...
  ),
  ...
```

### Ssh

Open an ssh connection to a server.

```
g ssh staging
g ssh production
```

### Update

Updates Golem.

```
g update
```

### Vhost

Creates a vhost for the project.

```
g vhost add
```

Note that _most_ commands provide help when called without params.

## Quiet mode

You can silence Golem (for instance when you run Golem within another process on the commandline) using the `quiet` flag:

```
g cache clear --quiet
```

This'll mute all output **except for errors**.
Note that the quiet flag is in beta! It will silence `Garp_Cli::lineOut()`, but some commands sneakily produce output without using the `Garp_Cli::lineOut()` method and will therefore not be silenced. 
These might be refactored in the future.
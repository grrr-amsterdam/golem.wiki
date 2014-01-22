# Golem CLI basics

First things first: it's a good idea to set the `g` alias to the Golem script:

```
alias g='php ~/Sites/golem/scripts/golem\.php'
```

(assuming that's the path where you've installed Golem)

The first time you start up Golem it will ask you for some system variables. Just ask honestly and it'll all work out.

You can now execute various Golem commands like this:

```
g cache clear
g snippet create from file
g admin add
```

And more interesting commands that'll all receive a documentation entry of their own in due time.

## Quiet mode

You can silence Golem (for instance when you run Golem within another process on the commandline) using the `quiet` flag:

```
g cache clear --quiet
```

This'll mute all output **except for errors**.
Note that the quiet flag is in beta! It will silence `Garp_Cli::lineOut()`, but some commands sneakily produce output without using the `Garp_Cli::lineOut()` method and will therefore not be silenced. 
These might be refactored in the future.
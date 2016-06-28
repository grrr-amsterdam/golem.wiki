# Building a new project
Setting up a new Garp project is easy. All you need is a Git repository you have access to.

### Running the build script
```
$ g build my_fluffy_project [repo-url]
```
This will create the folder *my_fluffy_project* and create a fresh Garp checkout in it.

The repository used will be **git@github.com/grrr-amsterdam/my_fluffy_project** - if this is not what you intended, specify the repo as the second parameter.

Note that new projects get most of their defaults from the [garp_scaffold](https://github.com/grrr-amsterdam.org/grrr-amsterdam/garp_scaffold) Git repository. Try to keep that folder up-to-date with useful new additions.

Right now Garp is still missing from your project. Add it as a subtree like so:
```
git subtree add -P garp --squash git@github.com:grrr-amsterdam/garp3 master
```
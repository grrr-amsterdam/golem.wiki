We use [Git subtrees](https://github.com/apenwarr/git-subtree) in all Garp projects, to push and pull changes to the Garp master repository.

In order to update the subtree, you can use:

```
sh garp/scripts/pull_changes.sh
```

To push the changes back to the subtree, use:

```
sh garp/scripts/push_changes.sh
```

Note that we *always* use the master branch for subtrees. 
Also note that any link to the original repository is severed. Files within the garp folder are considered part of the parent repo. 

This makes it a little harder to notice when you should push files back to the garp repository, so be wary of seeing the garp folder when checking git status.

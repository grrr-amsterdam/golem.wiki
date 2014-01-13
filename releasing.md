## Start a feature
Use this when you're starting your own feature, or to store any work in progress (may be pushed back to Bitbucket if you want).

```
$ g feature start my-feature-name
```

## Finish a feature
Finish the branch when it's ready to be merged into the develop branch, and essentially to go live.

```
$ g feature finish [my-feature-name]
```
If you omit the feature name and currently reside within a feature branch, you will finish the current feature branch.



## Start a release
These go live on staging before they are merged into master.

```
$ g release start [major]
```

Calling this without the *major* param (default) results in an increased *minor* semantic version number; the middle number in the triplet (n.**n**.n). When the *major* param is passed along, the first number is increased (**n**.n.n).

## Finish the release

```
$ g release finish
```

This finishes the release and merges it into master. Note that this is not necessary for live versions. Especially staging will often run a release branch instead of master.




## Start a hotfix

A hotfix branches off from master, and allows you to do some fixes that will be merged back into develop and master.

```
$ g hotfix start
```
This results in an increased 'patch' semantic version number; the last number in the triplet (n.n.**n**).

## Finish the hotfix

```
$ g hotfix finish
```



## Prerequisites
* semver (gem install semver)
* an up to date golem master branch
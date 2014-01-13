# Feature branches
Use this when you're starting your own feature, or to store any work in progress (may be pushed back to Bitbucket if you want).

```
$ g feature start my-feature-name
```

Finish the branch when it's ready to be merged into the develop branch, and essentially to go live.

```
$ g feature finish
```


# Release branches
Start a new release. These go live on staging before they are merged into master.

```
$ g release start
```

This results in an increased 'minor' semantic version number; the middle number in the triplet (n.**n**.n).

```
$ g release finish
```

This finishes the release and merges it into master. Note that this is not necessary for live versions. Especially staging will often run a release branch instead of master.


# Prerequisites
* semver (gem install semver)
* an up to date golem master branch
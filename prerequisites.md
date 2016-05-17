# Golem
An up to date golem master branch.
```
$ git clone git@github.com:grrr-amsterdam/golem
```

# Alias 'g'
An alias that points to *golem.php*
```
$ alias g='php ~/Sites/golem/scripts/golem.php'
```

# Environment: development
Add an entry to your ~/.bash_profile (and reload).
```
export APPLICATION_ENV=development
```

# Ruby < 3

Install preferably through RVM.

# Paths
Make sure these are in your path:
```
./node_modules/.bin
./vendor/bin
```

# Node Packages
Every site should be self-contained.
Dependencies should be defined in the site's `package.json`.
Install with `npm i`.
Make sure you’re running Node v4 or later.

# Ruby Packages
```
$ gem install semver
```

# Homebrew Packages
```
$ brew install git-flow
```

# Deployment prerequisites

Deploying requires [another set of prerequisites](deployment-prerequisites).
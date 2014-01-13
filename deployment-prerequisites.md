# Ruby 1.9.x

You need Ruby 1.9.x to deploy Garp 3 projects with Capistrano. Later Ruby versions will not work. [RVM](https://rvm.io/rvm/install) is highly recommended.

# Installing the Capistrano client

On OSX, install as follows:
```
$ sudo gem install capistrano
$ sudo gem install capistrano-ext
```

# Private / public key for Git authentication

Bitbucket needs to know who you are.
If you don't have a separate key for Bitbucket yet, generate one now:
```
$ ssh-keygen
```
By default, this will generate **~/.ssh/id_dsa** and **~/.ssh/id_dsa.pub**. Load the .pub file into your Bitbucket administration page:
1. Click your avatar, top right
2. Click *Manage account*
3. Find *SSH keys* in the menu on the left

*[Composer](https://getcomposer.org)* is a PHP package manager.

# Installing #
Installing through homebrew doesn't work properly at the time of writing, so do it manually:
```
$ curl -sS https://getcomposer.org/installer | php
$ mv composer.phar /usr/local/bin
```

## Environment variables ##
Make sure `/usr/local/bin` is in your PATH environment variable.

Also, add `./vendor/bin` to your PATH. So you can run the locally installed packages directly.


## Alias ##
Add this to `~/.bash_profile`:
```
alias "composer"="/usr/local/bin/composer.phar"
```

# Daily use #
```
$ composer update
$ composer install
```


# Run it #
After you create a `composer.json`, you can run the manager:
```
$ composer [command]
```
Or, if you need sudo:
```
$ sudo /usr/local/bin/composer.phar [command]
```

# Packages #
Find lots of packages:

https://packagist.org/search/


# Commiting
Grrr protocol:
Everything that should be in the runtime (on a web server, necessary for the 'gombal') should be placed under `require` in `composer.json`.
Everything that is only necessary for development on the project should be placed in `require-dev`. Also, the package should be added to `.gitignore`, for instance `vendor/phpunit`
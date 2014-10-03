# PHPUnit 3.7 #
Garp 3 uses Zend Framework 1, which is only compatible with PHPUnit version up to 3.5.15. Out-of-the-box, that is.
We [patched](https://github.com/mhujer/zf1/commit/177a075248f7df836b6991505c54ce848c553064) the Zend_Test classes to work with PHPUnit 3.7.

Install it through [Composer](http://code.grrr.nl/golem/wiki/composer) in `composer.json`:

```
#!javascript

{
    "require": {
        "phpunit/phpunit": "3.7.*"
    }
}

```


# PHPUnit 3.5 #


# PHPUnit 3.4 #
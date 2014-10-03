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
3.5 is a bitch to install. At the time of writing, I found it basically only possible through PEAR. You can do it with homebrew-php (sort of a successor to *josegonzales'* php packages), but with all the dependencies, one global old PHPUnit is just not workable.

# PHPUnit 3.4 #
PHPUnit 3.4 works pretty much the same as 3.5, as long as you don't use test methods like *assertInternalType*. After refactoring those calls, the Garp 3 tests work on this version.
Installing of 3.4 is also much easier than 3.5, because you can do it with PEAR through [Composer](http://code.grrr.nl/golem/wiki/composer):
```
{
	"repositories": [
		{
    		"type": "pear",
    		"url": "http://pear.phpunit.de"
		}
	],

	"require-dev": {
  	  "pear-pear.phpunit.de/PHPUnit": "3.4.*"
	}
}
```

However, as the [PHPUnit Pear channel](http://pear.phpunit.de) states, it will be shut down no later than december 2014.
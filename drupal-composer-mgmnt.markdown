# Drupal 8 Management using Composer

## References

* https://www.drupal.org/node/2471553
* https://www.lullabot.com/articles/goodbye-drush-make-hello-composer

## Setup Project

``` bash
cd Sources
composer create-project drupal-composer/drupal-project:~8.0 cms --stability dev --no-interaction
```

## Add Contributed Modules

You will use [Drupal Packagist site](https://packagist.drupal-composer.org) to get Drupal modules for _Composer_ instead of [standard Packagist site](http://packagist.org/)

All modules, themes and profiles are added to `contributed` folders. Check `composer.json` _"installer-paths"_ section.

Example installing modules and themes:
```bash
composer require drupal/migrate_upgrade 8.1.*@dev
composer require drupal/migrate_plus 8.1.*@dev
composer require drupal/bootstrap 8.1.*@dev
```

## Drupal and Module Update

To update any modules or Drupal core:

```bash
composer update
drush updb
```

## Known Issues

There is a serious performance issue with installing modules and themes using composer. Composer cache several `package.json` files from Drupal-composer site. Getting these files and caching theme takes time that sometimes can be really long based on internet traffic.  
You can try `-vvv` option in composer command to see exactly what composer is doing, and why it is taking so long.

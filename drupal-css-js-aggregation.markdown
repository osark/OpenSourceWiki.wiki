# Drupal: Disable CSS/JS aggregation

Disable CSS/JS aggregation without using the web interface.

## Drupal 7

In Drupal 7 CSS and JS aggregation configuration are stored in variables.

In `settings.php`, add the following lines at the end of the file:
```php
$config['preprocess_css'] = 0;
$config['preprocess_js'] = 0;
```

## Drupal 8

In Drupal 8 CSS and JS aggregation configuration are part of `system.performance` configuration. They are already disabled in `example.settings.local.php` file.

Copy and rename `example.settings.local.php` file to `/sites/default/settings.local.php`.  
In `settings.php` file, uncomment the condition to include `settings.local.php` around line 717.

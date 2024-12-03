## Background
Since Drupal 8, drush was installed via composer to run Drupal task like clearing cache, installing modules or themes, and configuration management.

[Drush launcher](https://github.com/drush-ops/drush-launcher) was the handy tool to wrap local `drush` installations for each project without invoking the `vendor/bin/drush` manually. Instead the drush launcher allows the developers to use `drush` directly regardless of the current directory and it find the local drush instance and invoke it in the background.

## Drush 12

Drush 12 introduced changes the broke the drush launcher that it's not usable any more with any project with using the Drush 12 version. The drush launcher project is now archived (read-only) and alternatives to be sought. 

## Direnv

An alternative solution to the drush launcher. Direnv is used as shell extension to add the local `drush` binary to the `PATH` variable based on the directory you are working from, and reset the `PATH` variable once you move outside the project directory.

### Installation
* https://direnv.net/docs/installation.html
* For Ubuntu `sudo apt install direnv`

### Shell activation
* https://direnv.net/docs/hook.html
* For bash `echo 'eval "$(direnv hook bash)"' >> ~/.bashrc`

### Per Project setup
In your Drupal project copy the `template.envcr` from this project repo files and rename it to `.envrc` in your project root. In terminal, once you changed the directory to the project root you should see the following message.

```bash
# direnv: error /home/path/to/drupa/project/.envrc is blocked. Run `direnv allow` to approve its content

# Run the following command once in the project directory.
direnv allow
```

In the future direnv will automatically detect the `.envrc` in the project root and you can use `drush` directly without worrying about the `vendor/bin` prefix or the nested directory relative path.


 
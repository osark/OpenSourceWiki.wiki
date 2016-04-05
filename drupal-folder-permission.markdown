# default/files Folder Permissions

After installing or downloading Drupal project, many issues occurs due to miss configured folder permissions, specially for `/sites/default/files` folder, specially if the system user is different than the user used by web server `www-data`, `apache` or `httpd`.

## Assumptions

* System user is `dev-user`  
  You can can get your current user using `id` Linux command.
* Web server user is `www-data`  
  This differs according to operating system and configured _Apache_ or _Nginx_ system. Check list of running processes and find the user that is running the web server.
* Drupal instance is installed at `/path/to/drupal`

## Fix Folder Permissions

```bash
cd /path/to/drupal
setfacl -Rm u:dev-user:rwX -m u:www-data:rwX sites/default/files
setfacl -Rdm u:dev-user:rwX -m u:www-data:rwX sites/default/files
```
To check that the permissions are properly set: 

    getfacl sites/default/files

The output should indicate that both users have permission to read and write in `sites/default/files`

## Common Issues

__Command not found__: You might get this error when running `setfacl/getfacl` commands. If you are using _Ubuntu_ or _Debian_ based distribution, make sure of the following:

1. You are working on a partition that has _ACL_ option and mounted with `acl` option enabled.
2. You have `acl` package installed: `sudo apt-get install acl`

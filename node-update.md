# Node.js Version Updates

## Prerequisite
Install Node.js. Running the following command will return version number
```bash
node --version
```

## Manage Node.js versions

There are three main methods to manage node versions automatically:

* [n](https://davidwalsh.name/upgrade-nodejs)
* [nvm](https://github.com/creationix/nvm/blob/master/README.markdown) (Doesn't support Windows)
* Manual Download  
  [Download node.js](https://nodejs.org/en/download/) installer for your system and it should update and download the latest version.

## Important Notes
* Node.js install global modules `node_modules` directory.
* Remember to add the global binary directory to your `$PATH` variables (for *nix systems) or `environment variables` (for windows).

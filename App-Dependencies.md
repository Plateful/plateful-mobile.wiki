To install app dependencies run `npm install`.
To install client dependencies, first install the bower command line utility:
`sudo npm install -g bower`
 and `bower install` (note: running `gulp` will also run `bower install`).

When adding new dependencies make sure to save them to the dependency list. For example: `bower install --save jquery`.

When adding bower dependencies, you will need to add the file path of the minified file to `gulpfile.coffee` to the paths.scripts.vendor object variable. Bower libraries are saved to the assets/components folder. This file is manually added, so we only load the minified file and not the entire library.
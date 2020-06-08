## Disabling tasks

Each task can be disabled by setting its configuration to `false`

```js
// Disable whole html task
exports.html = false;
```

Some tasks has specific settings which can be disabled too

```js
// Disable html minification
exports.html = { htmlmin: false };
```

## Development / production specific configuration

Configuration for `development` and `production` builds may need to be different, eg. disabling a task or changing task configuration. To allow this, configuration object can have `production` or `development` properties, which are merged recursively into the main configuration. These properties can appear at any level

[javascripts configuration](https://github.com/videinfra/static-website-builder/blob/master/tasks/javascripts/config.js)
```js
exports.javascripts = {
  webpack: {
    output: {
      // Default, in this example it's useless because either development or production will overwrite it
      filename: './[name].js',

      development: {
         // Overwrites filename in development mode
         filename: './[name].js',
      },
      production: {
         // Overwrites filename in production mode
         filename: './[name].js',
      },
    }
  },
  development: {
    webpack { /*... */ }
  },
  production: {
    webpack { /*... */ }
  }
};
```

## Default configurations

### [global](https://github.com/videinfra/static-website-builder/blob/master/tasks/global/config.js)
Global source file and destination folders where to compile / copy source into
```js
exports.paths = {
    src: './src',
    dest: './public',
};
```

### [browserSync](https://github.com/videinfra/static-website-builder/blob/master/tasks/browser-sync/config.js)
```js
exports.browserSync = {
  // See https://www.browsersync.io/docs/options for options
};
```

### [clean](https://github.com/videinfra/static-website-builder/blob/master/tasks/clean/config.js)
Clean tasks removes files from previous builds
```js
exports.clean = {
  // Patterns, relative to the destination folder, https://gulpjs.com/docs/en/getting-started/explaining-globs/
  patterns: ['assets/**', 'temp-folder']
};
```

### [data](https://github.com/videinfra/static-website-builder/blob/master/tasks/data/config.js)
Data task loads JS and JSON files to be used in the TWIG templates
```js
exports.data = {
    extensions: [
        // File extensions from which to load data
        'js',
        'json'
    ],

    loaders: {
        // Data loaders for extensions, allows to add custom loaders
        js: require('@videinfra/static-website-builder/tasks/data/data-loader-js'),
        json: require('@videinfra/static-website-builder/tasks/data/data-loader-json'),
    },

    // Group data by filename (without extension + cammelCase)
    // eg, person-names.js -> {'personNames': ...}
    groupByFileName: false,
};
```

By default all data from all files will be merged ignoring the filename. By settings `groupByFileName: true` filename will be used to group data, eg.

_person.json_
```json
{
  "name": "John"
}
```
will create an object and in templates which allows to use
```twig
{{ person.name }}
```

### [fonts](https://github.com/videinfra/static-website-builder/blob/master/tasks/clean/config.js)
Fonts task copies font files from source into destination folder
```js
exports.fonts = {
  // Glob list of files, which to ignore, relative to the font source folder
  // see https://gulpjs.com/docs/en/getting-started/explaining-globs/
  ignore: [],

  // Font file extensions
  extensions: ['woff2', 'woff', 'eot', 'ttf', 'svg', 'otf'],
};
```

### [html](https://github.com/videinfra/static-website-builder/blob/master/tasks/html/config.js)
HTML task copies html files from source into destination folder and minifies them.

To enable Twig rendering include Twig plugin in the plugin list
```js
exports.html= {
  // Filename extensions, TWIG plugin adds 'twig' extension
  extensions: ['html'],
  
  // Glob list of files, which to ignore
  // see https://gulpjs.com/docs/en/getting-started/explaining-globs/
  // TWIG plugin adds folders, 'macros', 'layouts', 'partials', 'shared' to the list
  ignore: [
  ],
  
  // Production only settings, overwrites default settings
  production: {
    // Enable HTML minification
    htmlmin: {}
  },
  
  // Development only settings, overwrites default settings
  development: {
    // Disable HTML minification
    htmlmin: false
  },
};
```

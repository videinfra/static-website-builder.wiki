##### Table of Contents  
[Configuration file](#configuration-file)  
[Disabling tasks](#disabling-tasks)  
[Development / production specific configuration](#development--production-specific-configuration)  
[Default configuration](#default-configuration)
* [global](#global)
* [browserSync](#browserSync)
* [clean](#clean)
* [data](#data)
* [fonts](#fonts)
* [html](#html)
* [icons](#icons)
* [images](#images)
* [javascripts](#javascripts)
* [sizereport](#sizereport)
* [static](#static)
* [stylesheets](#stylesheets)

[Plugins](#plugins)
* [SASS plugin](#sass-plugin)
* [TWIG plugin](#twig-plugin)
* [TWIG symfony plugin](#twig-symfony-plugin)
* [TWIG lodash plugin](#twig-lodash-plugin)

## Configuration file

By default builder will look for configuration file in [`config/config.js`](https://github.com/videinfra/static-website-builder/blob/master/init/default/config/config.js).

Configuration config.js path can be changed by:
- setting `BUILDER_CONFIG_FILE` environmental variable, it's relative to the project folder or
- passing `builder --config=config/config.js` argument, it's relative to the project folder.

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

## Default configuration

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

exports.paths = {
    browserSync: {
        // Server root directory, relative to the project
        // If not set then global dest folder
        'dest': null,
    }
};
```

### [clean](https://github.com/videinfra/static-website-builder/blob/master/tasks/clean/config.js)
Clean tasks removes files from previous builds
```js
exports.clean = {
  // Patterns, relative to the destination folder
  // see https://gulpjs.com/docs/en/getting-started/explaining-globs/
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

exports.paths = {
    data: {
        'src': 'html/data',
    }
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

### [fonts](https://github.com/videinfra/static-website-builder/blob/master/tasks/fonts/config.js)
Fonts task copies font files from source into destination folder
```js
exports.fonts = {
  // Glob list of files, which to ignore, relative to the font source folder
  // see https://gulpjs.com/docs/en/getting-started/explaining-globs/
  ignore: [],

  // Font file extensions
  extensions: ['woff2', 'woff', 'eot', 'ttf', 'svg', 'otf'],
};

exports.paths = {
    fonts: {
        'src': 'fonts',
        'dest': 'assets/fonts',
    }
};
```

### [html](https://github.com/videinfra/static-website-builder/blob/master/tasks/html/config.js)
HTML task copies html files from source into destination folder and minifies them.

To enable Twig rendering include Twig plugin in the plugin list
```js
exports.html= {
  // Filename extensions, TWIG plugin adds 'twig' extension
  extensions: ['html'],
  
  // Glob list of files, which to ignore, relative to the html source folder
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

exports.paths = {
    html: {
        'src': 'html',
        'dest': '',
    }
};
```

### [icons](https://github.com/videinfra/static-website-builder/blob/master/tasks/icons/config.js)
Icons task takes individual SVG icons and creates an SVG sprite `icons.svg`

```js
exports.icons = {
  // Glob list of files, which to ignore, relative to the icon source folder
  // see https://gulpjs.com/docs/en/getting-started/explaining-globs/
  ignore: [],

  // Filename extensions
  extensions: ['svg'],

  // SVG store configuration
  // see https://github.com/w0rm/gulp-svgstore
  svgstore: {},

  // SVG min configuration
  // see https://github.com/ben-eb/gulp-svgmin#plugins
  svgmin: [],
};

exports.paths = {
    icons: {
        'src': 'icons',
        'dest': 'assets/images',
    }
};
```

### [images](https://github.com/videinfra/static-website-builder/blob/master/tasks/images/config.js)
Images task copies all files from image source folder into destination folder
```js
exports.images= {
  // Glob list of files, which to ignore, relative to the image source folder
  // see https://gulpjs.com/docs/en/getting-started/explaining-globs/
  ignore: [],
};

exports.paths = {
    images: {
        'src': 'images',
        'dest': 'assets/images',
    }
};
```

### [javascripts](https://github.com/videinfra/static-website-builder/blob/master/tasks/javascripts/config.js)
Javascript task transpiles and bundles JS using Webpack and Babel
```js
exports.javascripts = {
    // Glob list of files, which to ignore, relative to the javascript source folder
    // see https://gulpjs.com/docs/en/getting-started/explaining-globs/
    ignore: [],

    // JS file extensions
    extensions: ['js', 'json'],

    // Instead of 'entry' we provide filename which list all entries
    entryList: '_entries.js',

    // Webpack configuration
    // see https://webpack.js.org/configuration/
    webpack: { /* ... */ },
};

exports.paths = {
    javascripts: {
        'src': 'javascripts',
        'dest': 'assets/javascripts',
    }
};
```

### [sizereport](https://github.com/videinfra/static-website-builder/blob/master/tasks/sizereport/config.js)
Size report task generates file size report after production build
```js
exports.sizereport = {
  // see https://www.npmjs.com/package/gulp-sizereport#options
};
```

### [static](https://github.com/videinfra/static-website-builder/blob/master/tasks/static/config.js)
Static task copies all files from static source folder into static destination folder
```js
exports.static = {
  // Glob list of files, which to ignore, relative to the static source path
  // see https://gulpjs.com/docs/en/getting-started/explaining-globs/
  ignore: [],
};

exports.paths = {
    static: {
        'src': 'static',
        'dest': '',
    }
};
```

### [stylesheets](https://github.com/videinfra/static-website-builder/blob/master/tasks/stylesheets/config.js)
Stylesheets task copies CSS files and runs them though postcss with autoprefixing and minification

To enable SASS/SCSS compiling include SASS plugin in the plugin list
```js
exports.stylesheets = {
  // Glob list of files, which to ignore, relative to the stylesheet source folder
  // see https://gulpjs.com/docs/en/getting-started/explaining-globs/
  ignore: [],

  // File extensions
  // SASS plugin adds 'scss'
  extensions: ['css'],

  // Auto prefixer options, set to `false` to disabled
  // see https://github.com/postcss/autoprefixer#options
  autoprefixer: {},

  // CSS nano, set to `false` to disabled
  // see https://cssnano.co/guides/optimisations
  cssnano: {},

  // PostCSS plugins and options, set to `false` to disabled
  // see https://github.com/postcss/postcss
  postcss: {
    plugins: [],
    options: {},
  },

  // Sourcemaps, set to `false` to disabled
  // see https://www.npmjs.com/package/gulp-sourcemaps
  sourcemaps: {
    init: {},
    write: {}
  },
};

exports.paths = {
    stylesheets: {
        'src': 'stylesheets',
        'dest': 'assets/stylesheets',
    }
};
```

## Plugins

### [SASS plugin](https://github.com/videinfra/static-website-builder/blob/master/plugins/sass.js)
Add SASS and SCSS file compilation

```js
exports.plugins = [
  require('@videinfra/static-website-builder/plugins/sass')
];
```
```js
exports.stylesheets= {
  // SASS options
  // see https://github.com/sass/node-sass#options
  sass: {
    includePaths: ['./node_modules'],
  },

  // Use legacy `node-sass` instead of modern `sass`
  legacy: true,
};
```

#### Using Dart SASS

```
npm install sass fibers --save
```
```js
const sass = require('gulp-sass');
sass.compiler = require('sass');

exports.stylesheets = {
    sass: {
        // Use Fiber for faster compilation
        fiber: require('fibers'),
    }
};
```

### [TWIG plugin](https://github.com/videinfra/static-website-builder/blob/master/plugins/twig.js)
TWIG support to render .twig templates into html

```js
exports.plugins = [
  require('@videinfra/static-website-builder/plugins/twig')
];
```
```js
exports.html = {
  // see https://github.com/twigjs/twig.js/
  twig: {},
};
```

### TWIG symfony plugin
Additional TWIG filters to mimic symfony:
- `humanize` - makes a technical name human readable
- `cdnify` - adds a CDN path to the url
- `version` - adds a random version string to the url

Additional TWIG functions to mimic symfony:
- `asset()` - adds a CDN and version string to the url

```js
exports.plugins = [
  require('@videinfra/static-website-builder/plugins/twig/symfony-filters'),
  require('@videinfra/static-website-builder/plugins/twig/symfony-functions')
];
```
```js
exports.html = {
  // List of CDNs when using symphony filters / funtions
  cdns: [],

  // Add file version number when using symphony filters / funtions
  version: false,
};
```

### TWIG lodash plugin
Additional TWIG filters from lodash:
- [`omit`](http://lodash.com/docs/#omit)
- [`pick`](http://lodash.com/docs/#pick)
- [`filter`](http://lodash.com/docs/#filter)
- [`reject`](http://lodash.com/docs/#reject)
- [`find`](http://lodash.com/docs/#find)

```js
exports.plugins = [
  require('@videinfra/static-website-builder/plugins/twig/lodash-filters'),
];
```
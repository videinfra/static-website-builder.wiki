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

Configuration for `development` and `production` builds may need to be different, eg. disabling a task or changing task configuration. To allow configuration object can have `production` or `development` properties, which are merged recursively into the main configuration. These properties can appear at any level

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
##### Table of Contents  
[Paths](#paths)  
[Config](#config)  

## Paths

```js
const getPaths = require('@videinfra/example-website-builder/lib/get-path');
```

#### `getPathConfig()`
Return path configuration object

```js
getPaths.getPathConfig(); // => {'src': '...', 'dest': '...', 'html': {'src': '...', 'dest': '...'}, ...}
```

#### `getSourcePath(task, ...paths)`
Returns task source path or paths, absolute paths.

If a task has a single source path, then returns a string, if a task has multiple source paths then returns an array of paths.
```js
getPaths.getSourcePath('html');
// => '/www/my-project/html/src/html'

getPaths.getSourcePath('html', 'foo', 'bar', 'baz.html');
// => '/www/my-project/html/src/html/foo/bar/baz.html'

getPaths.getSourcePath('example', 'baz.html');
// => ['/www/my-project/html/src/example-1/baz.html', '/www/my-project/html/src/example-2/baz.html']
```

#### `getSourcePaths(task, ...paths)`
Returns task source paths. Same as `getSourcePath` but always returns an array of paths even if there is a single path.

#### `getDestPath(task, ...paths)`
Returns task destination path
```js
getPaths.getDestPath('html'); // => 'public'
getPaths.getDestPath('html', 'foo', 'bar', 'baz.html'); // => '/www/my-project/public/foo/bar/baz.html'
```

#### `getProjectPath(...paths)`
Returns a path relative to the project folder. Project folder is a folder from which "builder" command is called.
```js
getPaths.getProjectPath(); // => '/www/my-project'
getPaths.getProjectPath('example/hello', 'world.txt'); // => '/www/my-project/example/hello/world.txt'
```
#### `getBuilderPath(...paths)`
Returns a path relative to the builderfolder. Builder folder is a `@videinfra/example-website-builder` package folder.
```js
getPaths.getBuilderPath();
// => '/www/my-project/node_modules/@videinfra/example-website-builder'

getPaths.getBuilderPath('example/hello', 'world.txt');
// => '/www/my-project/node_modules/@videinfra/example-website-builder/example/hello/world.txt'
```
## Config

```js
const getConfig = require('@videinfra/example-website-builder/lib/get-config');
```
#### `getConfig.getConfig()`
Returns full config, including all tasks, paths and preprocess functions
```js
getConfig.getConfig(); // => {'paths': {...}, 'tasks': {...}, 'preprocess': {...}, 'html': {...}, 'stylesheets': {...}, ...}
```

#### `getConfig.getTaskConfig(...paths)`
Returns a value from config object by path
```js
getConfig.getTaskConfig('javascripts', 'webpack' 'resolve'); // => {alias:{}}
```
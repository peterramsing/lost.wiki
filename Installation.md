- [Gulp](#gulp)
- [Grunt](#grunt)
- [Brunch](#brunch)
- [Stylus](#stylus)
- [JavaScript](#javascript)
- [Webpack](#webpack)
- [Meteor](#meteor)

&nbsp;

##### Gulp

- [Install NodeJS](https://tracker.iplocation.net/jqjv/)
- Install [Gulp](http://gulpjs.com): `npm install --global gulp`
- Install dev dependencies: `npm install --save-dev gulp gulp-postcss gulp-sourcemaps autoprefixer lost`
- Create a `gulpfile.js` with the following code:

```javascript
var gulp = require('gulp'),
    postcss = require('gulp-postcss'),
    sourcemaps = require('gulp-sourcemaps'),
    autoprefixer = require('autoprefixer'),
    lost = require('lost');

var paths = {
  cssSource: 'src/css/',
  cssDestination: 'dist/css/'
};

gulp.task('styles', function() {
  return gulp.src(paths.cssSource + '**/*.css')
    .pipe(sourcemaps.init())
    .pipe(postcss([
      lost(),
      autoprefixer()
    ]))
    .pipe(sourcemaps.write('./'))
    .pipe(gulp.dest(paths.cssDestination));
});

gulp.watch(paths.cssSource + '**/*.css', ['styles']);

gulp.task('default', ['styles']);
```
- Run `gulp`

This will watch your `src/css/` directory for any changes to CSS files and then
process them with Autoprefixer and Lost Grid (which will convert Lost Grid rules
into vanilla CSS code), create sourcemaps, and output the processed CSS and
sourcemaps to `dist/css/`.

&nbsp;

##### Grunt

- [Install NodeJS](https://tracker.iplocation.net/jqjv/)
- Install [Grunt](http://gruntjs.com): `npm install --global grunt-cli`
- Install dev dependencies: `npm install --save-dev grunt grunt-postcss grunt-autoprefixer grunt-contrib-watch lost`
- Create a `Gruntfile.js` with the following code:

```javascript
module.exports = function(grunt) {

  grunt.initConfig({

    postcss: {
      options: {
        map: true,
        processors: [
          require('lost')
        ]
      },
      dist: {
        src: 'src/css/style.css',
        dest: 'dist/css/style.css'
      }
    },

    autoprefixer: {
      single_file: {
        src: 'dist/css/style.css',
        dest: 'dist/css/style.css'
      }
    },

    watch: {
      files: ['src/css/style.css'],
      tasks: ['postcss', 'autoprefixer']
    }

  });

  grunt.loadNpmTasks('grunt-postcss');
  grunt.loadNpmTasks('grunt-autoprefixer');
  grunt.loadNpmTasks('grunt-contrib-watch');

  grunt.registerTask('default', ['watch']);

};
```

- Run `grunt`

This will watch your `src/css/style.css` file for any changes and then
process it with Autoprefixer and Lost Grid (which will convert Lost Grid rules
into vanilla CSS code), and output the processed CSS to `dist/css/style.css`.

&nbsp;

##### Brunch

- Install [NodeJS](http://nodejs.org)
- Install [Brunch](http://brunch.io/) `npm install -g brunch`
- Create a new Brunch project `brunch new https://github.com/brunch/dead-simple`
- Install [PostCSS](https://github.com/iamvdo/postcss-brunch) `npm install --save postcss-brunch`
- Install [Autoprefixer](https://github.com/postcss/autoprefixer) `npm install --save autoprefixer`
- Install [Lost](https://github.com/corysimmons/lost) `npm install --save lost`
- Update `brunch-config.coffee`
```coffee
exports.config =
  # See http://brunch.io/#documentation for docs.
  files:
    javascripts:
      joinTo: 'app.js'
    stylesheets:
      joinTo: 'app.css'
    templates:
      joinTo: 'app.js'
  plugins:
    postcss:
      processors: [
        require('autoprefixer')(),
        require('lost')
      ]
```

- Run `brunch watch`

This will watch your app/style.css file for any changes and then process it with Autoprefixer and Lost Grid (which will convert Lost Grid rules into vanilla CSS code), and output the processed CSS to public/app.css.

&nbsp;

##### Stylus
To use Lost with the Stylus preprocessor, use [PostStylus](https://github.com/seaneking/poststylus) and implement `poststylus('lost')` as a regular Stylus plugin:
```
stylus(css).use(poststylus('lost'))
```

See the [PostStylus Docs](https://github.com/seaneking/poststylus) for more examples (Gulp, Grunt, CLI, etc.).

&nbsp;

##### JavaScript

To use Lost directly with node.js

```javascript
var postcss = require('postcss');
var lost = require('lost');

postcss([ lost ]).process(css).then(function (result) {
    result.warnings().forEach(function (warn) {
        console.warn(warn.toString());
    });
    console.log(result.css);
});
```

To pass options through to Lost:
```javascript
var lost_options = {"gutter": "30px", "flexbox": "no-flex", "cycle": "auto"};

postcss([ lost(lost_options) ]).process(css).then(function (result) {
    result.warnings().forEach(function (warn) {
        console.warn(warn.toString());
    });
    console.log(result.css);
});
```


&nbsp;

##### Webpack

- Install [Lost](https://github.com/corysimmons/lost) `npm install --save lost`

To use Lost within your webpack config (assuming you have [postcss-loader](https://github.com/postcss/postcss-loader) installed & configured) : 

```
 postcss: [
    require('lost')
  ]
```

&nbsp;

##### Meteor

- Install [Lost](https://github.com/peterramsing/lost): `npm install --save-dev lost`
- If you don't have it install [juliancwirko:postcss](https://atmospherejs.com/juliancwirko/postcss) package: `meteor add juliancwirko:postcss`
- Remove Meteor `standard-minifier-css` package: `meteor remove standard-minifier-css`

Configure your `package.json` file (example):

```json
{
  "name": "Demo Lost app",
  "version": "1.0.0",
  "description": "",
  "author": "",
  "devDependencies": {
    "autoprefixer": "^6.3.5",
    "postcss-easy-import": "^1.0.1",
    "lost": "^6.7.2"
  },
  "postcss": {
    "plugins": {
      "postcss-easy-import": {},
      "lost": {},
      "autoprefixer": {"browsers": ["last 2 versions"]}
    }
  }
}
```

- restart Meteor app
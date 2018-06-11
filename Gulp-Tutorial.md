**automating tasks with gulp:**


`npm install -g gulp` or `npm install gulp --save-dev`

**There are three main commands Gulp provides:**

`gulp.task — defines a new task giving it a name, an array of dependencies and a callback function, which will be called when the task is run.`

`gulp.src — sets the source folder where files are located.`

`gulp.dest — sets the destination folder where files will be placed.`

The .pipe method is a default method in Node.js, to copy files from one directory to another.

`npm install gulp --save-dev`

**gulpfile.js**:

`var gulp = require('gulp');`

`gulp.task('default', function () {`

  `console.log('Hello World!');`

`});`


add some files to the src folder, to finally have something to play with. An index.html, a script.js and a style.css should be more than enough. These will serve as your source files, the only files you will be editing. Gulp will handle everything else.



`// gulpfile.js`
`var gulp = require('gulp');`
`var paths = {`
  `src: 'src/**/*',`
  `srcHTML: 'src/**/*.html',`
  `srcCSS: 'src/**/*.css',`
  `srcJS: 'src/**/*.js',`
  `tmp: 'tmp',`
  `tmpIndex: 'tmp/index.html',`
  `tmpCSS: 'tmp/**/*.css',`
  `tmpJS: 'tmp/**/*.js',`
  `dist: 'dist',`
  `distIndex: 'dist/index.html',`
  `distCSS: 'dist/**/*.css',`
  `distJS: 'dist/**/*.js'`
`};`
`gulp.task('default', function () {`
  `console.log('Hello World!');`
`});`

`gulp.task('copy', ['html', 'css', 'js']);`


E.g. Simple Copy taks in gulp:

`gulp.task('copy', function(){`
    `return gulp.src(['content-script/**/*.ts'])`
      `.pipe(gulp.dest('./dist2'));`
  `});`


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



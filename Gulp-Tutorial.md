**TypeScript to js Gulp:**

***** https://www.red-gate.com/simple-talk/dotnet/software-tools/developing-google-chrome-extension-using-angular-4/

***** https://github.com/jakubkaczmarek/ng-chrome-extension

**gulp basics:**

***** example https://gist.github.com/spboyer/6d0f1eec32d8446f9138

https://gist.github.com/spboyer/6d0f1eec32d8446f9138

https://andy-carter.com/blog/a-beginners-guide-to-the-task-runner-gulp

https://scotch.io/tutorials/automate-your-tasks-easily-with-gulp-js

https://semaphoreci.com/community/tutorials/getting-started-with-gulp-js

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
`var ts = require('gulp-typescript');`
`var exec = require('child_process').exec;`
`var browserify = require("browserify");`
`var source = require('vinyl-source-stream');`
`var buffer = require('vinyl-buffer');`
`var uglify = require('gulp-uglify');`
`var sourcemaps = require('gulp-sourcemaps');`
`var tsify = require("tsify");`
`gulp.task('ng-build', function(cb) {`
    `console.log('running ng build...');`
    `exec('ng build', function (err, stdout, stderr) {`
        `console.log(stdout);`
        `console.log(stderr);`
        `cb(err);`
        `return true;`
    `});`
`});`
`gulp.task('content-script', function() {`
    `return browserify({`
            `basedir: '.',`
            `debug: true,`
            `entries: 'content-script/boot.ts'`
        `})`
        `.plugin(tsify)`
        `.bundle()`
        `.pipe(source('content-script.js'))`
        `.pipe(buffer())`
        `.pipe(sourcemaps.init({loadMaps: true}))`
        `.pipe(uglify())`
        `.pipe(sourcemaps.write('./'))`
        `.pipe(gulp.dest('./dist/'));`
`});`
`gulp.task('default', ['ng-build', 'content-script']);`


`gulp.task('copy', ['html', 'css', 'js']);`


E.g. Simple Copy taks in gulp:

`gulp.task('copy', function(){`
    `return gulp.src(['content-script/**/*.ts'])`
      `.pipe(gulp.dest('./dist2'));`
  `});`


`gen-ts-refs`: Adds all of your TypeScript file paths into a file named typescriptApp.d.ts. This file will be used to support code help in some editors as well as aid with compilation of TypeScript files.
ts-lint: Runs a “linting” task to ensure that your code follows specific guidelines defined in the tsline.js file.

``compile-ts``: Compiles TypeScript to JavaScript and generates source map files used for debugging TypeScript code in browsers such as Chrome.

clean-ts: Used to remove all generated JavaScript files and source map files.

watch: Watches the folder where your TypeScript code lives and triggers the ts-lint, compile-ts, and gen-ts-refs tasks as files changes are detected.

`default`: The default Grunt task that will trigger the other tasks to run. This task can be run by typing gulp at the command-line when you’re within the typescriptDemo folder.


The gulp api is incredibly light containing 4 top level functions. They are

`gulp.task`

`gulp.src`

`gulp.dest`

`gulp.watch`

gulp.task defines your tasks. Its arguments are name, deps and fn.

Where name is a string, deps is an array of task names, and fn is the function that performs your task. Deps is optional so gulp.task in it's two forms are:


`gulp.task('mytask', function() {`
  `//do stuff`
`});`

`gulp.task('dependenttask', ['mytask'], function() {`
  `//do stuff after 'mytask' is done.`
`});`


gulp.src points to the files we want to use. It's parameters are globs and an optional options object. It uses .pipe for chaining it's output into other plugins.

gulp.dest points to the output folder we want to write files to.

gulp.src and gulp.dest used to simply copy files looks like:


`gulp.task('copyHtml', function() {`
  `// copy any html files in source/ to public/`
  `gulp.src('source/*.html').pipe(gulp.dest('public'));`
`});`


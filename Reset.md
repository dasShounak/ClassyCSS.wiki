Reset contains a set of css rules which actually _resets_ the html code.

Web browsers, by default, set some css rules which might be annoying during development.

For example, most modern web browsers like Google Chrome, Firefox, etc. sets a margin(around 20px, maybe) on all four sides to the `<body>` tag. Its useless when designing full-width websites.

This is where [reset](https://github.com/dasShounak/ClassyCSS/blob/master/sass/basic/reset.scss) comes in handy. You can also add, delete or modify the rules as per your needs.

### How to use it?
Reset is already compiled into the [classy.css](https://github.com/dasShounak/ClassyCSS/blob/master/css/classy.css) file. So, when you import that into your own _.css_ file, it will be present by default.

You can also separately compile the [reset.scss](https://github.com/dasShounak/ClassyCSS/blob/master/sass/basic/reset.scss) file into your css to use it. Open the command line or terminal and enter:
```sh
$ cd YOUR_PROJECT_DIRECTORY
$ sass sass/reset.scss css/screen.css
```

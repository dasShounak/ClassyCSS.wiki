### Import CSS

1. Copy the [classy.css](https://github.com/dasShounak/ClassyCSS/blob/master/css/classy.css) file in your project directory.
2. Create a new _screen.css_ file in the css directory.
3. Import the _classy.css_ file into your _screen.css_ file.
   ```css
   @import "classy.css";
   ```
4. Add your own rules below this.

### Customizing variables

1. Import the [classy.scss](https://github.com/dasShounak/ClassyCSS/blob/master/classy.scss) file into your _screen.scss_.
   ```scss
   @import "classy";
   ```
2. Change the variable values. For example, let's say you don't like the default red color. So, all you need to do is to just change the rgb, hsl, or hexadecimal code.

   ```scss
   $red: rgb(255, 10, 10);
   ```

   _The default is rgb(255,59,56)_

3. It's that simple!

_Refer [variables page](https://github.com/dasShounak/ClassyCSS/wiki/Variables) for the list of all available variables_

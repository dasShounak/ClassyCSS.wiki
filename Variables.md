## Colors

ClassyCSS provides **23** most used, pleasant colors including their shades to choose from:

| Variable         | Value              |
| :--------------- | :----------------- |
| `$black`         | `rgb(10,10,10)`    |
| `$black-light`   | `rgb(30,30,30)`    |
| `$black-lighter` | `rgb(40,40,40)`    |
|                  |                    |
| `$gray-darker`   | `rgb(60,60,60`)    |
| `$gray-dark`     | `rgb(75,75,75`)    |
| `$gray`          | `rgb(110,110,110)` |
| `$gray-light`    | `rgb(130,130,130`) |
| `$gray-lighter`  | `rgb(160,160,160`) |
| `$gray-lightest` | `rgb(200,200,200`) |
|                  |                    |
| `$white`         | `rgb(255,255,255)` |
| `$white-dark`    | `rgb(240,240,240)` |
| `$white-darkest` | `rgb(235,235,235)` |
|                  |                    |
| `$orange`        | `rgb(255,137,59)`  |
| `$red`           | `rgb(255,59,56)`   |
| `$yellow`        | `rgb(255,235,56)`  |
| `$green-dark`    | `rgb(39,150,84)`   |
| `$green-light`   | `rgb(59,255,56)`   |
| `$lime`          | `rgb(87,255,45)`   |
| `$cyan`          | `rgb(59,255,248)`  |
| `$blue`          | `rgb(59,144,255)`  |
| `$blue-dark`     | `rgb(0,70,161)`    |
| `$purple`        | `rgb(169,48,255)`  |
| `$pink`          | `rgb(255,92,228)`  |

You can easily change the **rgb** values or replace them with **hsl** or **hexadecimal code**, as per your need.  
You can also add more colors if you wish to.

To change the color values _inside_ you Sass file, all you need to do is put the **same** variable name **after** importing the [_classy.scss_](https://github.com/dasShounak/ClassyCSS/blob/master/classy.scss) file, and change the value.

```scss
@import "classy";
$red: rgb(255, 0, 0);
$purple: rgb(170, 50, 255);
```

## Font family

ClassyCSS comes with a set of **Sans Serif** and **Monospace** fonts by default:

| Variable             | Fonts                                                                                                                     |
| :------------------- | :------------------------------------------------------------------------------------------------------------------------ |
| `$family-sans-serif` | system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Ubuntu, "Helvetica Neue", Oxygen, Cantarell, sans-serif |
| `$family-monospace`  | Monospace                                                                                                                 |

Add custom fonts at the **beginning** of the list and keep others as fallback(recommended).

## Font weight

| Variable           | Weight |
| :----------------- | :----: |
| `$weight-light`    | `300`  |
| `$weight-normal`   | `400`  |
| `$weight-medium`   | `500`  |
| `$weight-semibold` | `600`  |
| `$weight-bold`     | `700`  |

## Text alignment

All text aligns are stored in a map:

```scss
$text-align: (
  "centered": "center",
  "left-aligned": "left",
  "right-aligned": "right",
  "justified": "justify",
);
```

## Sizes

Font sizes used in typography are stored in another map:

```scss
$sizes: (
  "size1": "3rem",
  "size2": "2.75rem",
  "size3": "2.5rem",
  "size4": "2.25rem",
  "size5": "2rem",
  "size6": "1.75rem",
  "size7": "1.5rem",
  "size8": "1.25rem",
  "size9": "1rem",
  "size10": "0.75rem",
);
```

You can change the values and units.

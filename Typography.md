### Important

You **must** use `text` class wherever you want to apply typography styles.

---

## Font Weight

| Class         | Weight value |
| ------------- | :----------: |
| `is-light`    |    `300`     |
| `is-normal`   |    `400`     |
| `is-medium`   |    `500`     |
| `is-semibold` |    `600`     |
| `is-bold`     |    `700`     |

Example :-

#### Input

```html
<div class="text is-light">This is light text</div>
<div class="text is-bold">This is bold text</div>
```

#### Output

<pre>
This is light text  
<b>This is bold text</b>
</pre>

## Text Alignment

| Class              | Alignment |
| ------------------ | :-------: |
| `is-centered`      | `center`  |
| `is-left-aligned`  |  `left`   |
| `is-right-aligned` |  `right`  |
| `is-justified`     | `justify` |

Example :-

#### Input

```html
<div class="text is-centered">This text is center aligned</div>
<div class="text is-right-aligned">This text is right aligned</div>
```

#### Output

<pre>
<div align='center'>This text is center aligned</div>
<div align='right'>This text is right aligned</div></pre>

## Font Style

| Class            |                                                          |
| ---------------- | :------------------------------------------------------- |
| `is-capitalized` | Transforms the first character of each word to uppercase |
| `is-uppercased`  | Transforms all characters to uppercase                   |
| `is-lowercased`  | Transforms all characters to lowercase                   |
| `is-italic`      | Transforms the font style to italic                      |

Example:-

#### Input

```html
<div class="text is-uppercased">This text is uppercased</div>
<div class="text is-capitalized">This text is capitalized</div>
<div class="text is-italic">This text is italic</div>
```

#### Output

<pre>
THIS TEXT IS UPPERCASED  
This Text Is Capitalized  
<i>This text is italic</i></pre>

## Font Family

| Class           | Family     |
| --------------- | ---------- |
| `is-sans-serif` | Sans Serif |
| `is-monospace`  | Monospace  |

_Refer [variables](https://github.com/dasShounak/ClassyCSS/wiki/Variables) for default fonts._

## Font Size

| Class        | Size       |
| ------------ | ---------- |
| `has-size1`  | `3rem`     |
| `has-size2`  | `2.75rem`  |
| `has-size3`  | `2.5rem `  |
| `has-size4`  | `2.25rem ` |
| `has-size5`  | `2rem `    |
| `has-size6`  | `1.75rem ` |
| `has-size7`  | `1.5rem `  |
| `has-size8`  | `1.25rem ` |
| `has-size9`  | `1rem `    |
| `has-size10` | `0.75rem ` |

`.has-size1` is the largest  
`.has-size10` is the smallest

_You can change the sizes as per your preference._

```html
<div class="text has-size1">This text has size 1</div>
<div class="text has-size6">This text has size 6</div>
<div class="text has-size10">This text has size 10</div>
```

## `This text has size 1`

#### `This text has size 6`

###### `This text has size 10`

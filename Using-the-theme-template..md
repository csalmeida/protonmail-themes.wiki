# Theme template.
There's a template provided that allows anyone that knows a bit a about `SCSS` to quickly generate a theme.
This template does not style every single element of ProtonMail's UI and sticks to changing the `color` of elements rather than `position` or `font`. Feel free to extend and adapt this template to your needs.

You can find the template on the `Themes` folder, it's called `theme_template.scss`.

## Creating a theme from the template.
Sass was used to enable users and contributors to create themes without having to create a styling sheet from scratch. In order to create a theme it will require that at least you have [basic knowledge of how variables work in Sass](http://sass-lang.com/guide).

### 1. Setting color palette.
Decide at least four colors you would like to use in your theme, then replace the `hex` values on the following variables:

``` sass
$base: #1C1C1C;
$search: #000;
$highlight: #2FBF71;
$navigation: #fff;
```

Each variable applies to a certain area of the UI. The `$base` color changes the top and side navigation bars so this color will be prominent. The `$search` color on the other hand only applies to the search element. The `$highlight` color tends to be applied to elements that need contrast, for instance the compose button. Finally the `$navigation` variable sets the color of navigation links.

#### (Optional) Changing other variables.
There is another set of variables available that will change elements that tend to fall out of the groups defined earlier. This could include content boxes, warnings, or elements that usually show up on the Settings part of the app. Feel free to experiment changing these if you are looking for a bit more customization (for adding more to the theme you can also extend the template, we'll get to this later).

``` sass
$text_color: #0d0d0d;
$extra_color: #e6eaf0;
$danger_color: #d62646;
$warning_color: #ffaa00;
```

### 2. Compiling the template from SASS into a CSS theme.
This project [includes a way of compiling themes using Gulp](https://github.com/csalmeida/protonmail-themes/wiki/Project-setup-and-theme-compilation) but the way you do this is entirely up to you. You could do it through the command line, perhaps you use [Atom](https://atom.io/) and a plugin to compile your `.scss` files into CSS as you write them. Use [Webpack](https://webpack.js.org/) or [Sassmeister](https://www.sassmeister.com/). This project can compile your theme by running `npm run theme-build`, provided that dependencies were installed and your theme named was defined on the `.env` file.

Regardless of the way you choose to do this you should end up with a `theme_template.css` *not* `.scss`.

### 3. (Optional) Extending you theme.
Editing the variables can create a decent theme but you might want to further develop it and style as many elements as you like. Well you can! Just add the extra CSS to `theme_template.scss`. If you want to change the style of elements that already have been styled you can use the commented sections as a guide to find them:

``` sass
// ================================= \\
// ========== HORIZONTAL =========== \\
// ========== NAVIGATION =========== \\
// ============= BAR =============== \\
// ================================= \\
```

### Final touches.
Test your theme on ProtonMail and re-iterate as needed. When you're done rename the `.css` to your theme name and you're done! If you think your theme is *cool* you can submit a pull request and add it to this repo so everyone can use it.

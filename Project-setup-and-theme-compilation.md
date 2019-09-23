Once you for `protonmail-themes` you might want to setup the project. This streamlines the development of your themes by allowing `.scss` files to be *transpiled* collectively.

# Initial setup
This is possible by running a few npm scripts powered by [Gulp](https://gulpjs.com/), this requires [NodeJS](https://nodejs.org/en/) installed. After forking/cloning the repository run the following commands:
```bash
cd protonmain-themes
npm install
```
Your dependencies should be installed in a few minutes.

# Creating a theme
Themes can be created in `/templates` and should be contained on a folder with the same name of the theme. For instance:
```
/templates
    /new_theme
        /new_theme.scss
```

After creating your theme folder and file, `new_theme.scss` should look similar to this snippet:
```scss
/*! =========================================== *
 * Template THEME
 * Version: 3.12.0
 * Author: You name here
 * Website: Your website here
 * Tweets Your twitter handle
 * =========================================== */

// Change colors here and they will change everywhere.
$base: #1C1C1C;
$search: #000;
$highlight: #2FBF71;
$navigation: #fff;

$text_color: #0d0d0d;
$extra_color: #e6eaf0;
$danger_color: #d62646;
$warning_color: #ffaa00;

@import '../styles';
//other partials
```

The snippet assumes that only colors are going to be changed, however you can extend or edit further by making changes to `_styles.scss` or [adding your custom partials](https://sass-lang.com/guide). You can refer to [our guide on editing templates](https://github.com/csalmeida/protonmail-themes/wiki/Using-the-theme-template) for more information.

# Compiling themes
Once you've created one or multiple themes in the `/templates` folder they need to be compiled to CSS before being ready to use on ProtonMail. There are two helpful commands to compile themes:
```
*// Compiles themes as changes are made.*
npm run watch

*// Compiles all themes.*
npm run build
```

The `watch` task will keep on the lookout for any new themes that are created or changes made to themes that are already present, while the `build` task will compile themes each time you run it. 



If you have any questions please feel free to drop me an email!
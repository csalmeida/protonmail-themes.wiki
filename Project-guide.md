# Project guide
A  breakdown of how the project works in its current state.

## Themes folder
Ready to use themes are stored here and can be copied over to appearance tab on your ProtonMail settings.
These themes are compiled `.scss` templates into a final `.css`.

## Templates folder
The templates folder holds the styles for the themes as well as their particular color palettes. All themes import their styles from the `_styles.scss` partial and this is the file that should be changed when fixing a bug in styling. On the other hand theme colors can be changed in their original files. For instance to change the green lume theme change the variables at `/template/gree_lume/green_lume.scss`.

## gulpfile.js
This file makes sure templates get converted into themes by making two commands available (NodeJS required). Most of the time there's no need to change this file. These commands can be run from your terminal:

```
// Compiles themes as changes are made.
npm run watch

// Compiles all themes.
npm run build
```

# Contributing
Everyone who is learning or already has a grasp of SASS and CSS is encouraged to contribute to the project. If you're applying a fix to `gulpfile.js` or any other files there's not set rules for now. However most contributions are usually theme related and we recommend that the respective `.scss` file is changed in favor of the compiled stylesheet in order to make these changes permanent. These can be found at `/templates`.

## Quick setup guide
*Required for theme creation only*
Before making a contribution you might want to setup the project in order to test fixes and compile themes. Install NodeJS, after forking/cloning this repository install dependencies:
```
cd protonmail-themes
npm install
```

Themes can be created by duplicating and renaming the [example theme folder](templates/theme_example) and its `.scss` file to the theme name. Then edit that file by chaging the color variables. You can also extend the theme by editing the `_styles.css` partial or by creating a custom one.

Two commands are available to compile themes:
```
// Compiles themes as changes are made.
npm run watch

// Compiles all themes.
npm run build
```

# Is there something missing?
If your question wasn't addressed here please feel free to drop us a line.
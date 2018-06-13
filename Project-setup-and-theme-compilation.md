Once you for `protonmail-themes` you might want to setup the project. This streamlines the development of your themes by allowing `.scss` files to be *transpiled* individually or collectively.

# Initial setup
This is possible by running a few npm scripts powered by [Webpack](https://webpack.js.org/), this requires [NodeJS](https://nodejs.org/en/) installed. After forking/cloning the repository run the following commands:
```
cd protonmain-themes
npm install
```
Your dependencies should be installed in a few minutes.

# Compiling a single theme
A theme can be created from the theme template. by editing the `theme_template.scss` file. In order to do this edit the file and add your colors in, [you can use the wiki page on templates](https://github.com/csalmeida/protonmail-themes/wiki/Using-the-theme-template) to guide you. Once you're happy with your theme, setup a `.env` file if you haven't already. The scripts will look to this file for the template path and for a theme name when a single one is issued. Initially, your file should look similar to this:

```
THEME_NAME=theme_name_not_set
TEMPLATE_PATH=templates
MODE=development
```

This was taken out of `.example.env`. If you don't know what you're doing you can simply edit the name of your theme to one of your choice or if you would like to work on more than one theme at a time check the section below.

You should now be ready to compile your theme and use it. You can do this by running the following command:
```
npm run theme-build
```

This command looks for `theme_template.scss` on `/templates` and transpiles it into CSS on the `/themes` folder. In this case the theme would be named `theme_name_not_set.css`. You can then copy that code you your Protonmail account and use your theme.

# Compiling multiple themes at once
You can also compile multiple themes at once. Start by duplicating the `theme_template.scss` from the `/templates` folder as many times as the themes you plan to create. Then, rename the themes, each should have a unique name.

Additionally, you should also create an `.env` file if you haven't already done so. Check the previous example or [the `.example.env` provided](https://github.com/csalmeida/protonmail-themes/blob/master/.example.env) in the repository. This will define the name of the folder to look for your templates. 

This should be `/templates` by default and provided you have your brand new themes on this folder you can run the following command to compile them:
```
npm run theme-build-all
```
The script should create a `.css` file for each theme and store it on the `/themes` folder.

If you have any questions please feel free to drop me an email!
TMCP supports custom plugins, and includes a few which you can reference as an example. The included plugins also serve to give TMCP enough base functionality to make it a useful tool out of the box. Without plugins, TMCP would have no results to search for, and would thus be pretty useless.

Plugins are powered by JavaScript, and optionally some CSS.

## Where to put plugins

Plugins are located in the `plugins` folder that exists next to the application executable. When you download the program, it will come with this folder inside of the zip file already. You can easily access this folder by clicking on the "Open plugins folder" button in the "Extras" section of the settings page.

Each folder inside `plugins` represents a theme, with the structure looking something like this:

```
plugins
└─── plugin-name
     ├── config.json
     ├── my-plugin-script.js
     ├── my-plugin-styles.css
     └── my-plugin-icon.png
```

TMCP will automatically detect plugins placed here whenever it loads.

## Getting started with making a plugin

Every plugin must have a `config.json` file and at least one JS file. Your config file should look like this:

```json
{
  "name": "My Plugin",
  "description": "This plugin is really great because I said so.",
  "icon": "./my-plugin-icon.png",
  "scripts": [
    "my-plugin-script.js"
  ],
  "styles": [
    "my-plugin-styles.css"
  ]
}
```

Every plugin requires a `name`, a `description`, and at least one JS file in the `scripts` array. The `styles` array and `icon` are optional.

Your icon will appear next to your plugin in the settings page, and will be the default icon that appears next to search results that your plugin has provided. No matter what size the image is, it will only ever be displayed at 16x16, so no need to make one that is overly detailed.

You'll want to have the [dev tools open](https://github.com/christopherwk210/tmcp/wiki#how-do-i-open-the-dev-tools) in order to effectively develop your plugin.

If you want to have TMCP recognize changes to your plugin without having to restart, you can click on "Reload TMCP" in the "Extras" section of the settings page.
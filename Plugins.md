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

## How to make plugins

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
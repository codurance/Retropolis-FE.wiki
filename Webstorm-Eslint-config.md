### A guide to configure Webstorm to use the project's eslint configuration

1. Go to `Settings` -> `ESLint` and then click `Manual ESLint Configuration`

1. After you do that specify the ESLint package to be `~/WebstormProjects/retropolis-fe/node_modules/eslint` (the directory may not be the same, but you have to choose the one from the `node_modules)

1. Then click the `Configuration File` and choose the only element in the dropdown. (it should be something like .../retropolis-fe/.eslintrc.js)


> **Pro Tip!:** You can change the `Reformat code` shortcut and bind the same shortcut to the `Fix ESLint Problems` so it automatically fixes on the reformat code.
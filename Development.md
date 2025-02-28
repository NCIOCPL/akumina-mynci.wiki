## General Development

One of the challenges with our Akumina setup is that we don't have local environments for developers to work on. Our development processes below are designed as workarounds for that fact.

### CSS Development

At the moment the easiest route we have for CSS Development is to edit the main `digitalworkplace.custom.css` file via the browser developer tools and then backport changes locally once ready.

### JavaScript Development

For JavaScript there are two primary options: Developer Tools and Tampermonkey

#### Developer Tools

First, you can edit pre-existing code in the `digitalworkplace.custom.js` file directly in the browser. On Pre-Prod this should not be minimized and you can make changes by:

- Setting a breakpoint at the top of the file
- Editing the file to modify your code, and saving
- Resuming code execution
- Backporting your modified code locally

> [!TIP]
> Remember to copy your modified code before refreshing the page or you will lose it

#### Tampermonkey

For more extensive changes or for code that does not yet exist in the file, particularly for widget development, you can use the Chrome extension Tampermonkey. Tampermonkey can inject JavaScript straight into the window's globals, which is essentially all we do with the `digitalworkplace.custom.js` file anyway. 

- [Install Tampermonkey](https://www.tampermonkey.net/index.php?browser=chrome)
- Go to [Chrome's extension management](chrome://extensions/) and turn on the "developer mode" toggle in the top right
- Go to the Tampermonkey extension and create a new userscript (TBD, export this userscript and include it in the codebase):

```js
// ==UserScript==
// @name         Akumina Editing
// @namespace    https://.cancer.gov/
// @version      2025-02-27
// @description  Testing Akumina functions
// @author       James Frank
// @match        https://mynci-preprod.cancer.gov/*
// @icon         https://www.cancer.gov/profiles/custom/cgov_site/themes/custom/cgov/static/images/design-elements/icons/favicons/favicon.ico
// @grant        none
// ==/UserScript==

(function(widget, properties) {
    'use strict';
    console.log("Extra scripts for Akumina loaded via Tampermonkey");

    window.tempWidget_data = function(data){
        // This callback receives "data" which is the widget data
        // This callback must return the data after manipulation
        return(data)
    }

    window.tempWidget_ui = function(control, properties){
        // This callback receives "control" which is the HTML element for the widget
        // This callback receives "properties" which is the widget properties object
    }
    return
})();
```

- Go to settings for your userscript and tell it to run at `document start`
- Go to the Pre-Prod front end and open the JavaScript console. If all works well, you should see a note at the very top of the console that additional scripts have been loaded
- You can now perform your JS development in the Tampermonkey extension and when done backport your changes locally

## Testing on Pre-Prod

Once all your changes are checked in locally you can test them on Pre-Production. This requires running them through the development pipelines.

- Check in your code changes on your branch
- Push up your branch and create your PR
- Let any required checks finish
- Verify with other developers that they are not working on anything at the moment

> [!Caution]
> Since there is only one environment and all developers use it, we have to coordinate who has what code deployed to it. Only one developer can work at a time.

- Go to the [Deploy Site workflow](https://github.com/NCIOCPL/akumina-mynci/actions/workflows/deploy.yml)
- Run the workflow with the relevant options based on the [deployment page](https://github.com/NCIOCPL/akumina-mynci/wiki/Deployment)
- If you are working on widgets, you will likely need to clear the widget cache:
    - Go to [mynci-appmanager-preprod.cancer.gov](https://mynci-appmanager-preprod.cancer.gov)
    - Go to Management Apps > Widget Manager
    - Click "Cache Widget Instances"

## Setup for Running Builds Locally

If you are just modifying the JS, CSS, and widgets and then checking in for the remote build and testing on the Pre-Prod site, no need to do these steps. This is only if you wan to be able to run `npm run build` to execute webpack locally. 

- Install NVM: `brew install nvm`
- Check out the repository
- `cd` repo/site
- `nvm install` (`nvm use` subsequent times)
- `npm install`
# Creating mods for Startup Company

Creating mods for Startup Company is super easy.
The game is done in Javascript and all mechanics are available for you to discover.

### Install Mods

If the path does not exist, you have to create the `mods` folder manually. 
Your mod needs to be placed in an subdirectory of `mods`, e.g. `mods/furnituremod`. **Make sure to select the beta folder that matches your current version.**

| OS | Path |
| -- | ---- |
| Windows | `%USERPROFILE%\Saved Games\Startup Company\beta19\mods` |
| OS X | `~/Library/Application Support/Startup Company/SaveData/beta19/mods` |
| Linux | `~/.StartupCompany/beta19/mods` |

##### Hints
* `~/` is an unix shortcut for your home directory.
* Make sure, your Finder does not hide the `~/Libary` folder. [Click here](http://osxdaily.com/2016/12/12/show-user-library-folder-macos-sierra/) to learn more.

#### File Structure

The file structure should looks like this:

* `mod.json` Metadata describing the mod
* `start.js` The main Javascript file containing the actual mod

#### mod.json
A simple JSON file containing basic information about the mod. the image in `imageUrl` will be scaled down to max-width 70 pixels.

```json
{
    "name": "Furniture Mod",
    "author": "Jonas Hovgaard",
    "description": "Adds additional furniture to Startup Company"
}
```

#### start.js
A Javascript containing the main logic for your mod. It is basically a Javascript module initialized using `require`. The game will fire different events on your mod allowing you to manipulate with the game at the right time. 

Here is an example of the start.js file for our furniture mod:

```javascript
let _modPath;

exports.initialize = (modPath) =>{
    _modPath = modPath;
    Database.items.push(
        {
            id: 29,
            name: "coffeetable",
            imagePath: `${modPath}images/coffee-table1-{orientation}.png`,
            price: 100,
            bonus: 0.5,
            width: 2,
            height: 2,
            tier: 1,
            placementOffset: [
                {top: -420, left: 100},
                {top: -420, left: 100},
                {top: -420, left: 100},
                {top: -420, left: 100},
            ]
        }
    );
};

exports.onLoadGame = settings => {};
exports.onNewHour = settings => {};
exports.onNewDay = settings => {};
exports.onUnsubscribe = done => {};
```
In the above example you can see how we use `modPath` to access custom images located in our mod folder. You can do this with any kind of media formats. 

Also notice how we have prepared 3 additional methods (`onLoadGame`, `onNewHour`, `onNewDay`, `onUnsubscribe`) allowing you to manipulate with the savegame/settings object.

## Debugging and development
You can use the build-in Chrome Developer Tools by adding the `--dev` launch options in Steam (https://i.imgur.com/qxs69eg.png). You're allowed to discover methods and implementations but remember Copyright is still in place, even that you have access to the source code. This means you are **not** allowed to reuse, copy or redistribute any part of the source code of Startup Company except for mods and workshop items specifically made for Startup Company.

## Example
A working example of a Startup Company mod can be downloaded here: 

https://github.com/hovgaardgames/startupcompany/raw/master/furnituremod.zip

## Tips

| Description   | Javascript    |
| ------------- | ------------- |
| Get current bank balance      | `GetRootScope().settings.balance` |
| Send email      | `GetRootScope().sendMail(sender, title, body)` |
| Add notification | `GetRootScope().addNotification(message, inGameHoursUntilAutoClose)` |

#### Libraries

Included Libraries:

| Library | Access | Documentation |
|--------|--------|---------------|
| Lodash | `_.someFunction();` |[Documentation](https://lodash.com/docs/4.17.4)|
| jQuery | `$.someFunction();` |[Documentation](https://api.jquery.com/)|

#### Persistent Data

You are able to store data in the user's savegame. You can add your own object to the `settings` object, which can contain everything you can imagine.
```javascript
GetRootScope().settings.furnitureMod = {
    preferredColor: 'red', 
    usedChairs = [...]
}
```

**Hint:** Please make sure, that `furnitureMod` equals the name you specified in your `mod.json`. Otherwise the game could crash or your settings could be modified by another mod.

#### Components
To add a new component, add the following code to you initialize method (in start.js):

```javascript
ComponentNames.MyNewComponent = 'MyNewComponent';

Components.push({
    name: ComponentNames.MyNewComponent,
    employeeLevel: Enums.EmployeeLevels.Beginner,
    icon: modPath + 'images/mynewcomponent.png',
    employeeTypeName: Enums.EmployeeTypeNames.Developer,
    type: ComponentTypes.Component,
    produceHours: 2
});
```
Modules share the same array as component. To add a module you do it like this:

```javascript
ComponentNames.MyNewModule = 'MyNewModule';

Components.push({
    name: ComponentNames.MyNewModule,
    employeeLevel: Enums.EmployeeLevels.Beginner,
    icon: modPath + 'images/mynewmodule.png',
    type: ComponentTypes.Module,
    employeeTypeName: Enums.EmployeeTypeNames.Developer,
    requirements: {
        BlueprintComponent: 1,
        WireframeComponent: 2,
        GraphicsComponent: 1
    }
});
```
#### Competitors
Competitors are the companies that make offers when you bid on contracts. To add additional competitors, you do it like this:

```javascript
Database.competitors.push(
    {name: 'New Competitor', competitiveness: 1.0 },
)
```
`competitiveness` defines how low a price the competitor bids. The value should between 1.0 and 1.6. The lower the value the lower the price per hour.

#### Languages
To add new languages to the game, you simply have to provide a json file containing all the translations. You can find the original English translation file, by enabling Developer Mode, click Sources, find en.json and simply copy the content to your local json file.

To add the language to the game, add the following line to your `initialize` method:
```javascript
    Database.languages.push({ name: 'Danish', key: 'da', path: _modPath + 'da.json' });
```

To add single translations, you can use the function
```javascript
Modding.addTranslation(key, { en: 'english value' , de: 'german value'});
```
The abbreviations of the languages are according to the ISO 639-1 standard.

#### Custom Dialogs and Menu Items
If you want to make your own dialog, you can do this by providing a controller method, a view and information about the menu item you need.

In Startup Company dialogs are called views. Each view has it's own HTML file. The game is using AngularJS (1) to compile the HTML, so you can use any functionality available in Angular.

Views are defined in the `exports.view` array like this (inside your start.js's initialize method):
```javascript
exports.views = [
    {
        name: 'mymod',
        viewPath: _modPath + 'view.html',
        controller: function ($rootScope) {
            this.name = 'Jonas';
        }
    }
]
```

My view.html looks like this:
```html
<h1>
    <i class="fa fa-cubes"></i>
    Hello from your future mod!
    <i class="fa fa-times pull-right close-button" close-all-ui></i>
</h1>

<div class="padding"><h4>Hello {{mymodCtrl.name}}. Nice to meet you.</h4></div>
```

Last, you need to add a new icon to the menu in the bottom of the game. You do this my adding the following line to your `initialize` method:
```javascript
Modding.setMenuItem({
    name: 'mymod',
    tooltip: "My Mod",
    tooltipPosition: 'right',
    faIcon: 'fa-cubes',
    badgeCount: 0,
});
```
**Properties:**

| Property | Description |
| ------------- | ------------- |
| name | The `name` property has to be equal to the name of your view. |
| tooltip | The tooltip shown when hovering the icon |
| tooltipPosition | The direction of the shown tooltip |
| faIcon | The icon to be used, for example "fa-cubes". See icons here: http://fontawesome.io/icons/ |
| badgeCount| Sets a number shown as a badge next to the icon |

To update the badge count of a menuItem you can do it like this:
```javascript
Modding.setMenuItemBadgeCount('mymod', 5);
```

#### Cleaning up
If you're manipulating with internal objects or arrays it's important to test if player's savegames are still working after unsubscribing. To clean up, we can use the `onUnsubscribe` event. The method only returns a `done` method, that you have to call when you're done cleaning up.

Here is an example of how you clean up all savegames:
```javascript
exports.onUnsubscribe = done => {
    //Restores everything to prepare for unsubscription from Steam Workshop
    const re = /^sg_.*json$/;
    Remote.app.getAllFiles(files => {

        const savegames = files.filter(file => re.test(file));

        savegames.forEach((file, index) => Helpers.LoadSettings(file, settings => {
            //TODO: Clean up settings object
            Remote.app.saveFile(file, JSON.stringify(settings));
            
            if (index === savegames.length - 1) {
                done();
            }
        }));
    });
}
```
#### Accessing the background worker
Startup Company is doing a lot of it's logic in a background worker. This is done to decrease UI lag.

If you're manipulating with game objects like RackDevices, Servers, ProductTypes, Competitors, EmployeeTypes etc, you'll have to update the background worker too.

Here's an example of adding a custom product type:
```javascript

exports.initialize = (modPath) => {
  // Setup new product type in background worker.
  ProductTypeNames['MyNewProductType'] = 'MyNewProductType';
  ProductTypes.push({
        name: ProductTypeNames.MyNewProductType,
        incomePerUserPerDay: 0.06,
        faIcon: 'fa-share-square-o',
        features: [
            FeatureNames.LandingPage,
            FeatureNames.CommentFunctionality
        ],
        audienceMatches: [
            MarketingInterests.Travel
        ]
    });
}

exports.onBackgroundWorkerStart = (modPath) => {
  // Setup new product type in background worker.
  ProductTypeNames['MyNewProductType'] = 'MyNewProductType';
  ProductTypes.push({
        name: ProductTypeNames.MyNewProductType,
        incomePerUserPerDay: 0.06,
        faIcon: 'fa-share-square-o',
        features: [
            FeatureNames.LandingPage,
            FeatureNames.CommentFunctionality
        ],
        audienceMatches: [
            MarketingInterests.Travel
        ]
    });
}
```
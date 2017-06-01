# Creating mods for Startup Company

Creating mods for Startup Company is super easy.

The game is done in Javascript and all mechanics are available for you to discover.

Mods are installed in the Startup Company folder on your machine (Documents/Startup Company). If you haven't installed any mods you have to create a `mods` folder in the root of the Startup Company folder.

Each mod must reside in it's own folder.

The file structure should looks like this:

* `mod.json` Metadata describing the mod
* `start.js` The main Javascript file containing the actual mod

## mod.json
A simple JSON file containing basic information about the mod. the image in `imageUrl` will be scaled down to max-width 70 pixels.

```json
{
    "name": "furnituremod",
    "displayName": "Furniture Mod 1.2",
    "description": "Adds additional furniture to Startup Company",
    "imageUrl": "http://www.example.org/mod-thumbnail.jpg"
}
```

## start.js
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
```
In the above example you can see how we use `modPath` to access custom images located in our mod folder. You can do this with any kind of media formats. 

Also notice how we have prepared 3 additional methods (`onLoadGame`, `onNewHour`, `onNewDay`) allowing you to manipulate with the savegame/settings object.

## Debugging and development
You can use the build-in Chrome Developer Tools by pressing `F12` while the game is focused. You're allowed to discover methods and implementations but remember Copyright is still in place, even that you have access to the source code. This means you are **not** allowed to reuse, copy or redistribute any part of the source code of Startup Company.

## Example
A working example of a Startup Company mod can be downloaded here: 

https://www.dropbox.com/s/fh6o128998up7bl/furnituremod.zip?dl=1

## Tips

| Description   | Javascript    |
| ------------- | ------------- |
| Get current bank balance      | `GetRootScope().settings.balance` |
| Send email      | `GetRootScope().sendMail(sender, title, body)` |
| Add notification | `GetRootScope().addNotification(message, inGameHoursUntilAutoClose)` |

#### Components
To add a new component, add the following code to you initialize method (in start.js):

```javascript
ComponentNames.MyNewComponent = 'MyNewComponent';

Components.push({
    name: ComponentNames.MyNewComponent,
    employeeLevel: EmployeeLevels.Beginner,
    icon: modPath + 'images/mynewcomponent.png',
    employeeTypeName: EmployeeTypeNames.Developer,
    type: ComponentTypes.Component,
    produceHours: 2
});
```
Modules share the same array as component. To add a module you do it like this:

```javascript
ComponentNames.MyNewModule = 'MyNewModule';

Components.push({
    name: ComponentNames.MyNewModule,
    employeeLevel: EmployeeLevels.Beginner,
    icon: modPath + 'images/mynewmodule.png',
    type: ComponentTypes.Module,
    employeeTypeName: EmployeeTypeNames.Developer,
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
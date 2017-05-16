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
    modPath = modPath;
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
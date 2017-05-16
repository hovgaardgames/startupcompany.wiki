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
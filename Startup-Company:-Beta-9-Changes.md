### Revised Product Functionality 
Changes the mechanics of product feature. You now have to combine framework and features with product types to create a new product. Each product is upgradeable creating a new version of the product and deprecating the existing one.

### Major performance optimizations
* Change most of the scopes for dialogs to be isolated, meaning most dialogs are now working independent and are not affected by other parts of the game.
* Rendering of office items/workstations now only happens every 150ms instead of every 10ms (fast-forward speed) which greatly reduces CPU stress.
* Grid system has been greatly simplified, causing a massive drop in watchers. From ~1800 to ~150.
* Removed incredible slow watcher causing $digest to happen 15x times more often (!!)(edited)

### New icons for components and modules
Beautiful new icons for both components and modules.

### Added 2 new buildings
You now start in a small office building and you're then able to upgrade to two new and bigger office buildings.

### Updated from Electron 1.4.3 to 1.6.2
This will hopefully fix issue where game would crash at load

### Redesigned Lead Developer 
The lead dev is now much more simplified, only requiring one click and works exactly like developers

### 42 other bug fixes
See them all here: https://github.com/hovgaardgames/startupcompany/issues?q=is%3Aclosed+milestone%3A%22Beta+9%22
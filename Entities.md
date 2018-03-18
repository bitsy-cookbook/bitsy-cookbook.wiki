Entities are the different things you can put down in a room. They are 8 pixels high and wide (8x8). Each pixel can use the tile/sprite color or background color. Entities can also be animated or not.

## Avatar
This is the entity the player has control over using the arrow keys or swipe controls. 

The avatar entity uses the sprite color.

## Tiles
Tiles can be walked over by the avatar, like floor, carpet or ground.

A tile can be set to be a wall, which means forms a barrier and cannot be walked over.

Tiles use the tile color. Typically this is a color that doesn't stand out as much as the sprite color.

## Items
An item is collectable by the avatar. When the avatar bumps into the item, the avatar actually moves into the item's space in the room, and the item is removed from the board. Any dialog the item has will then be presented, and the item's entry in the [[inventory]] will increase by one.

Items use the sprite color. This means they usually stand out from the background and floor and wall tiles.

Items are often used for one-time dialog points. You can also make them invisible by not turning any of the item's pixels on.

Items can be placed on top of exits or endings. The exit will be followed, taking the avatar to its destination, and then the item's dialog will be activated and inventory count will be increased.

## Sprites
A sprite is a permanent entity. It can be bumped into by the avatar multiple times. 

Bumping into a sprite does not affect any inventory entries, but by using dialog commands [[variables]] can be read and changed.

## Hacks
* [Directional Avatar](https://github.com/seleb/bitsy-hacks/blob/master/dist/directional%20avatar.js) - flips the player's sprite based on directional movement
* [Permanent Items](https://github.com/seleb/bitsy-hacks/blob/master/dist/permanent%20items.js) - prevent some items from being picked up
* [Solid Items](https://github.com/seleb/bitsy-hacks/blob/master/dist/solid%20items.js) - treat some items like sprites that can be placed multiple times
* [Transparent Items](https://github.com/seleb/bitsy-hacks/blob/master/dist/transparent%20sprites.js) - makes all sprites have transparent backgrounds
* [Unique Items](https://github.com/seleb/bitsy-hacks/blob/master/dist/unique%20items.js) - items which, when picked up, remove all other instances of that item from the game
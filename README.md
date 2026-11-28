# friGame

friGame is a blazingly fast 2D game development library for the browser, written by Franco Bugnano.

It started as a porting of the excellent [gameQuery](https://github.com/onaluf/gameQuery)
library by Selim Arsever in order to use the HTML5 `<canvas>` element, but it has developed
since then its own set of unique features.

Version 3 is a complete rewrite in TypeScript.
It breaks backwards compatibility to make the API easier to use, and it targets any modern browser.

## Installation

```
npm install frigame3
```

## Quick start

```ts
import { Animation } from "frigame3/dist/Animation.js";
import { canvasRenderer } from "frigame3/dist/canvasRenderer.js";
import { Playground } from "frigame3/dist/Playground.js";
import { ResourceManager } from "frigame3/dist/ResourceManager.js";
import { Sprite } from "frigame3/dist/Sprite.js";

const rm = new ResourceManager();
const walk = rm.addResource(
  new Animation({
    imageURL: "walk.png",
    type: "horizontal",
    numberOfFrame: 4,
    rate: 200,
  }),
);
await rm.preload();

const playground = new Playground(canvasRenderer);
playground.scenegraph.addChild(
  new Sprite({ animation: walk, left: 100, top: 100 }),
);
```

By default, the renderer looks for an element with `id="playground"` and creates a canvas
inside it, sized to the element.
Add the element to your HTML and link `frigame.css`:

```html
<link rel="stylesheet" href="frigame.css" />
<div id="playground" style="width: 800px; height: 600px"></div>
```

## Features

- Sprites with animations, movement, collision detection, callbacks, transforms and blend modes
- Sprite groups that group their children into layers, with optional cropping and rounded borders
- Rectangles with solid colors or gradients, borders and rounded corners
- A pluggable renderer, with a 2D Canvas implementation included
- Resource manager for preloading, with progress reporting
- Audio mixer with single-channel and multi-channel playback
- Tweening for any object property, with easing functions
- Screen shake with configurable frequency and decay
- Optional keyboard and gamepad state polling
- Tilemaps whose tiles can be animated sprites or colored rectangles
- Isometric sprites, groups, rectangles and tilemaps
- Depth-sorted groups that keep children ordered by their y position
- A full-featured 2D vector math class
- Zero runtime dependencies

## Examples

The `demo/` directory contains complete example games.

## Documentation

The documentation is at [frigame.org](https://frigame.org/).

## License

MPL-2.0


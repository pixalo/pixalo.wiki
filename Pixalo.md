The `Pixalo` class is the most important class.
- ⚠️ This class provides everything from initialization to full access to all `Pixalo` features.
- ⚡ To render and start building a game, you need to fully learn this class.
- 🪄 Using this class is very easy.

# Getting Start
```js
const game = new Pixalo('#canvas', {
    width: 800,
    height: 600,
    fps: 60,
    quality: 2,
    background: 'transparent',
    resizeTarget: 'window',
    grid: GridConfig{}|Boolean,           // See Grid class documentation
    collision: CollisionConfig{}|Boolean, // See Collision class documentation
    physics: PhysicsConfig{}|Boolean,     // See Physics class documentation
    camera: CameraConfig{}|Undefined      // See Camera class documentation
});
```

### Key Points
- `Flexibility`: Most parameters are optional and come with default values.
- `Configuration Merging`: If selector is an object, it will be merged with the config.
- `Worker Environment`: The worker parameter is automatically detected.
- `Advanced Settings`: Each of the `grids`, `physics`, `collision`, and `camera` systems can be defined as complex objects with detailed configurations.

> An initialization is performed here. Note that the `game` variable is used throughout the documentation examples and is associated with this class.

# Quick Access
- [Public Methods](#public-methods)
- [Constants](#constants)

# Public Methods

## Quality Control

### `quality(value)`: Number | Pixalo
Gets or sets the rendering quality multiplier for the canvas.

| Name | Type | Default |
|------|------|---------|
| value | Number | undefined |

**Usage Examples:**
```javascript
// Get current quality
const currentQuality = pixalo.quality();

// Set quality to 2x for high DPI displays
pixalo.quality(2);
```

---

## Event System

### `on(eventName, callback)`: Pixalo
Registers an event listener for specified event(s).

| Name | Type | Default |
|------|------|---------|
| eventName | String\|Array\|Object | - |
| callback | Function | - |

**Usage Examples:**
```javascript
// Single event
pixalo.on('ready', () => console.log('Engine ready!'));

// Multiple events
pixalo.on(['start', 'stop'], (data) => console.log('Game state changed'));

// Object notation
pixalo.on({
    'ready': () => console.log('Ready'),
    'update': (deltaTime) => console.log('Update:', deltaTime)
});
```

### `one(eventName, callback)`: Pixalo
Registers a one-time event listener that automatically removes itself after first execution.

| Name | Type | Default |
|------|------|---------|
| eventName | String\|Array\|Object | - |
| callback | Function | - |

**Usage Examples:**
```javascript
// Single one-time event
pixalo.one('ready', () => console.log('This runs only once'));

// Multiple one-time events
pixalo.one(['start', 'render'], () => console.log('First occurrence'));
```

### `trigger(eventName, data)`: Pixalo
Triggers all listeners registered for the specified event(s).

| Name | Type | Default |
|------|------|---------|
| eventName | String\|Array | - |
| data | Any | undefined |

**Usage Examples:**
```javascript
// Trigger single event
pixalo.trigger('custom-event', { score: 100 });

// Trigger multiple events
pixalo.trigger(['game-over', 'save-score'], playerData);
```

### `off(eventName, callback)`: Pixalo
Removes an event listener from specified event(s).

| Name | Type | Default |
|------|------|---------|
| eventName | String\|Array | - |
| callback | Function | - |

**Usage Examples:**
```javascript
const handler = () => console.log('Handler');
pixalo.on('update', handler);

// Remove specific handler
pixalo.off('update', handler);

// Remove from multiple events
pixalo.off(['start', 'stop'], handler);
```

---

## Timer System

### `timer(callback, delay, repeat = true)`: Symbol
Creates a repeating timer that executes a callback at specified intervals.

| Name | Type | Default |
|------|------|---------|
| callback | Function | - |
| delay | Number | - |
| repeat | Boolean | true |

**Usage Examples:**
```javascript
// Repeating timer (every 1000ms)
const timerId = pixalo.timer(() => {
    console.log('Timer tick');
}, 1000);

// One-time timer
const oneTimeId = pixalo.timer(() => {
    console.log('Execute once');
}, 2000, false);
```

### `timeout(callback, delay)`: void
Creates a one-time timer that executes a callback after specified delay.

| Name | Type | Default |
|------|------|---------|
| callback | Function | - |
| delay | Number | - |

**Usage Examples:**
```javascript
// Execute after 3 seconds
pixalo.timeout(() => {
    console.log('3 seconds passed');
}, 3000);
```

### `clearTimer(timerId)`: Boolean
Removes a timer by its ID.

| Name | Type | Default |
|------|------|---------|
| timerId | Symbol | - |

**Usage Examples:**
```javascript
const timerId = pixalo.timer(() => console.log('tick'), 1000);
// Later...
pixalo.clearTimer(timerId);
```

### `delay(ms)` (async): Promise<void>
Returns a Promise that resolves after specified milliseconds.

| Name | Type | Default |
|------|------|---------|
| ms | Number | - |

**Usage Examples:**
```javascript
// Using with async/await
async function gameSequence() {
    console.log('Starting...');
    await pixalo.delay(2000);
    console.log('2 seconds later');
}

// Using with .then()
pixalo.delay(1000).then(() => {
    console.log('1 second passed');
});
```

---

## Background Management

### `addBackground(source, config = {})`: Pixalo
Adds a background layer with specified source and configuration.

| Name | Type | Default |
|------|------|---------|
| source | String\|Image | - |
| config | Object | {} |

**Usage Examples:**
```javascript
// Simple background
pixalo.addBackground('background.jpg');

// Background with configuration
pixalo.addBackground('sky', {
    id: 'sky',
    parallax: 0.5,
    repeat: true
});
```

### `removeBackground(layerId)`: Pixalo
Removes a background layer by its ID.

| Name | Type | Default |
|------|------|---------|
| layerId | String | - |

**Usage Examples:**
```javascript
pixalo.removeBackground('sky');
```

### `updateBackground(layerId, config)`: Pixalo
Updates configuration of an existing background layer.

| Name | Type | Default |
|------|------|---------|
| layerId | String | - |
| config | Object | - |

**Usage Examples:**
```javascript
pixalo.updateBackground('sky', {
    parallax: 0.8,
    opacity: 0.5
});
```

### `clearBackgrounds()`: Pixalo
Removes all background layers.

**Usage Examples:**
```javascript
pixalo.clearBackgrounds();
```

### `getBackground(layerId)`: Pixalo
Retrieves a background layer by its ID.

| Name | Type | Default |
|------|------|---------|
| layerId | String | - |

**Usage Examples:**
```javascript
const skyLayer = pixalo.getBackground('sky');
```

### `setBackgroundOrder(layerId, zIndex)`: Pixalo
Sets the rendering order of a background layer.

| Name | Type | Default |
|------|------|---------|
| layerId | String | - |
| zIndex | Number | - |

**Usage Examples:**
```javascript
pixalo.setBackgroundOrder('mountains', 1);
pixalo.setBackgroundOrder('clouds', 2);
```

### `setBackgroundVisible(layerId, visible)`: Pixalo
Sets the visibility of a background layer.

| Name | Type | Default |
|------|------|---------|
| layerId | String | - |
| visible | Boolean | - |

**Usage Examples:**
```javascript
// Hide background
pixalo.setBackgroundVisible('rain', false);
// Show background
pixalo.setBackgroundVisible('rain', true);
```

---

## Grid System

### `enableGrid()`: Pixalo
Enables the grid system for rendering.

**Usage Examples:**
```javascript
pixalo.enableGrid();
```

### `disableGrid()`: Pixalo
Disables the grid system rendering.

**Usage Examples:**
```javascript
pixalo.disableGrid();
```

### `toggleGrid()`: Pixalo
Toggles the grid system on/off.

**Usage Examples:**
```javascript
// Toggle grid visibility
pixalo.toggleGrid();
```

### `setGridSize(width, height = width)`: Pixalo
Sets the size of grid cells.

| Name | Type | Default |
|------|------|---------|
| width | Number | - |
| height | Number | width |

**Usage Examples:**
```javascript
// Square grid cells (32x32)
pixalo.setGridSize(32);

// Rectangular grid cells (32x64)
pixalo.setGridSize(32, 64);
```

### `setGridColors(color, majorColor)`: Pixalo
Sets the colors for grid lines and major grid lines.

| Name | Type | Default |
|------|------|---------|
| color | String | - |
| majorColor | String | - |

**Usage Examples:**
```javascript
pixalo.setGridColors('#cccccc', '#333333');
```

### `setGridLineWidth(lineWidth, majorLineWidth)`: Pixalo
Sets the line width for grid lines and major grid lines.

| Name | Type | Default |
|------|------|---------|
| lineWidth | Number | - |
| majorLineWidth | Number | - |

**Usage Examples:**
```javascript
pixalo.setGridLineWidth(1, 2);
```

### `setMajorGrid(every, color, lineWidth)`: Pixalo
Configures major grid lines that appear every N cells.

| Name | Type | Default |
|------|------|---------|
| every | Number | - |
| color | String | - |
| lineWidth | Number | - |

**Usage Examples:**
```javascript
// Major grid line every 10 cells
pixalo.setMajorGrid(10, '#ff0000', 3);
```

### `setGridBounds(bounds)`: Pixalo
Sets the boundaries where grid should be rendered.

| Name | Type | Default |
|------|------|---------|
| bounds | Object | - |

**Usage Examples:**
```javascript
pixalo.setGridBounds({
    x: 0, y: 0,
    width: 1000, height: 800
});
```

### `setGridOrigin(x, y)`: Pixalo
Sets the origin point for grid rendering.

| Name | Type | Default |
|------|------|---------|
| x | Number | - |
| y | Number | - |

**Usage Examples:**
```javascript
pixalo.setGridOrigin(100, 100);
```

### `setGridVisibilityRange(minZoom, maxZoom)`: Pixalo
Sets the zoom range where grid is visible.

| Name | Type | Default |
|------|------|---------|
| minZoom | Number | - |
| maxZoom | Number | - |

**Usage Examples:**
```javascript
// Grid visible between 0.5x and 2x zoom
pixalo.setGridVisibilityRange(0.5, 2);
```

### `snapToGrid(x, y)`: Object
Snaps coordinates to the nearest grid intersection.

| Name | Type | Default |
|------|------|---------|
| x | Number | - |
| y | Number | - |

**Usage Examples:**
```javascript
const snapped = pixalo.snapToGrid(157, 243);
// Returns nearest grid coordinates
```

### `getGridCell(x, y)`: Object
Gets the grid cell coordinates for given world coordinates.

| Name | Type | Default |
|------|------|---------|
| x | Number | - |
| y | Number | - |

**Usage Examples:**
```javascript
const cell = pixalo.getGridCell(100, 200);
// Returns {x: cellX, y: cellY}
```

### `cellToWorld(cellX, cellY)`: Object
Converts grid cell coordinates to world coordinates.

| Name | Type | Default |
|------|------|---------|
| cellX | Number | - |
| cellY | Number | - |

**Usage Examples:**
```javascript
const worldPos = pixalo.cellToWorld(5, 10);
// Returns world coordinates for cell (5, 10)
```

---

## Game Loop Control

### `start()`: Pixalo
Starts the game loop and resumes all timers and audio.

**Usage Examples:**
```javascript
pixalo.start();
```

### `stop()`: Pixalo
Stops the game loop and pauses all timers and audio.

**Usage Examples:**
```javascript
pixalo.stop();
```

### `clear()`: void
Clears the canvas and fills it with background color.

**Usage Examples:**
```javascript
pixalo.clear();
```

### `reset()`: void
Resets the engine state, clearing all entities, events, and timers.

**Usage Examples:**
```javascript
// Complete engine reset
pixalo.reset();
```

---

## Debug System

### `enableDebugger()`: Pixalo
Enables the debug overlay and entity debug visualization.

**Usage Examples:**
```javascript
pixalo.enableDebugger();
```

### `disableDebugger()`: Pixalo
Disables the debug overlay and entity debug visualization.

**Usage Examples:**
```javascript
pixalo.disableDebugger();
```

### `log(...args)`: Pixalo
Logs debug information to console (only when debugger is active).

| Name | Type | Default |
|------|------|---------|
| ...args | Any | - |

**Usage Examples:**
```javascript
pixalo.log('Player position:', player.x, player.y);
```

### `info(...args)`: Pixalo
Logs info message to console (only when debugger is active).

| Name | Type | Default |
|------|------|---------|
| ...args | Any | - |

**Usage Examples:**
```javascript
pixalo.info('Game started successfully');
```

### `warn(...args)`: Pixalo
Logs warning message to console (only when debugger is active).

| Name | Type | Default |
|------|------|---------|
| ...args | Any | - |

**Usage Examples:**
```javascript
pixalo.warn('Low performance detected');
```

### `error(...args)`: Pixalo
Logs error message to console (only when debugger is active).

| Name | Type | Default |
|------|------|---------|
| ...args | Any | - |

**Usage Examples:**
```javascript
pixalo.error('Failed to load asset:', assetId);
```

---

## Asset Management

### `loadAsset(type, id, src, config = {})` (async): Promise<Object>
Loads an asset (image, spritesheet, tiles, or audio) asynchronously.

| Name | Type | Default |
|------|------|---------|
| type | String | - |
| id | String | - |
| src | String | - |
| config | Object | {} |

**Usage Examples:**
```javascript
// Load image
await pixalo.loadAsset('image', 'player', 'path/player.png');

// Load spritesheet
await pixalo.loadAsset('spritesheet', 'character', 'path/char.png', {
    columns: 4, rows: 2, width: 32, height: 32
});

// Load tileset
await pixalo.loadAsset('tiles', 'terrain', 'path/tiles.png', {
    tileSize: 32,
    tiles: {
        grass: [0, 0],
        stone: [1, 0]
    }
});

// Load audio
await pixalo.loadAsset('audio', 'bgm', 'music.mp3', {
    loop: true, volume: 0.8
});
```

### `getAsset(id)`: Object | null
Retrieves a loaded asset by its ID.

| Name | Type | Default |
|------|------|---------|
| id | String | - |

**Usage Examples:**
```javascript
const playerAsset = pixalo.getAsset('player');
```

### `deleteAsset(id)`: Pixalo
Removes an asset from memory.

| Name | Type | Default |
|------|------|---------|
| id | String | - |

**Usage Examples:**
```javascript
pixalo.deleteAsset('old-texture');
```

### `clearAssets()`: Pixalo
Removes all loaded assets from memory.

**Usage Examples:**
```javascript
// Clear all assets (useful for level transitions)
pixalo.clearAssets();
```

---

## Entity Management

### `defineAnimation(name, keyframes, options = {})`: Pixalo
Defines a reusable animation that can be applied to entities.

| Name | Type | Default |
|------|------|---------|
| name | String | - |
| keyframes | Array | - |
| options | Object | {} |

**Usage Examples:**
```javascript
pixalo.defineAnimation('fadeIn', [
    { opacity: 0, offset: 0 },
    { opacity: 1, offset: 1 }
], {
    duration: 1000,
    easing: 'ease-in-out'
});
```

### `append(id, config = {})`: Entity
Creates and adds an entity to the game world.

| Name | Type | Default |
|------|------|---------|
| id | String\|Entity | - |
| config | Object | {} |

**Usage Examples:**
```javascript
// Simple entity
const player = pixalo.append('player', {
    x: 100, y: 100,
    width: 32, height: 32
});

// Entity with image
pixalo.append('enemy', {
    x: 200, y: 150,
    asset: 'enemy-sprite',
    physics: { mass: 1 }
});
```

### `getAllEntities()`: Map
Returns a Map of all entities in the game world.

**Usage Examples:**
```javascript
const entities = pixalo.getAllEntities();
console.log(`Total entities: ${entities.size}`);
```

### `getSortedEntitiesByZIndex()`: Array
Returns an array of entities sorted by their z-index (back to front).

**Usage Examples:**
```javascript
const sortedEntities = pixalo.getSortedEntitiesByZIndex();
// Entities ordered by rendering depth
```

### `find(entityId)`: Entity | undefined
Finds and returns an entity by its ID.

| Name | Type | Default |
|------|------|---------|
| entityId | String | - |

**Usage Examples:**
```javascript
const player = pixalo.find('player');
if (player) {
    player.move(10, 0);
}
```

### `findByClass(className)`: Array
Finds all entities that have the specified CSS class.

| Name | Type | Default |
|------|------|---------|
| className | String | - |

**Usage Examples:**
```javascript
const enemies = pixalo.findByClass('enemy');
enemies.forEach(enemy => enemy.kill());
```

### `isEntity(target)`: Boolean
Checks if the given object is an Entity instance.

| Name | Type | Default |
|------|------|---------|
| target | Any | - |

**Usage Examples:**
```javascript
if (pixalo.isEntity(someObject)) {
    someObject.show();
}
```

### `kill(entityId)`: Boolean
Removes an entity from the game world.

| Name | Type | Default |
|------|------|---------|
| entityId | String | - |

**Usage Examples:**
```javascript
// Remove enemy entity
pixalo.kill('enemy-1');
```

---

## Collision System

### `enableCollisions()`: Pixalo
Enables the collision detection system.

**Usage Examples:**
```javascript
pixalo.enableCollisions();
```

### `disableCollisions()`: Pixalo
Disables the collision detection system.

**Usage Examples:**
```javascript
pixalo.disableCollisions();
```

### `checkCollision(entity1, entity2)`: Object | Boolean
Checks collision between two specific entities.

| Name | Type | Default |
|------|------|---------|
| entity1 | Entity | - |
| entity2 | Entity | - |

**Usage Examples:**
```javascript
const player = pixalo.find('player');
const enemy = pixalo.find('enemy');
const collision = pixalo.checkCollision(player, enemy);

if (collision) {
    console.log('Collision detected!');
}
```

### `checkGroupCollision(group1, group2)`: Object | Boolean
Checks collisions between two groups of entities.

| Name | Type | Default |
|------|------|---------|
| group1 | Array | - |
| group2 | Array | - |

**Usage Examples:**
```javascript
const bullets = pixalo.findByClass('bullet');
const enemies = pixalo.findByClass('enemy');
const collision = pixalo.checkGroupCollision(bullets, enemies);

if (collision) {
    pixalo.kill(collision.entity1.id);
    pixalo.kill(collision.entity2.id);
}
```

---

## Tile Map System

### `createTileMap(config)`: Object
Creates a new tile map with specified configuration.

| Name | Type | Default |
|------|------|---------|
| config | Object | - |

**Usage Examples:**
```javascript
const tileMap = pixalo.createTileMap({
    layers: {
        ground: pixalo.tileMap.fillBoxWith('G'),
        objects: [
            'WWWWWWWWWWWWWWWWWWW',
            'W                 W',
            'W     B     T     W',
            'W   T    B        W',
            'W         T     B W',
            'W     B           W',
            'W T       B     T W',
            'WWWWWWWWWWWWWWWWWWW'
        ]
    },
    tiles: {
        G: 'tiles.grass',
       // ...
    }
});
```

### `renderTileMap(tilemap)`: Pixalo
Sets the active tile map for rendering.

| Name | Type | Default |
|------|------|---------|
| tilemap | Object | - |

**Usage Examples:**
```javascript
pixalo.renderTileMap(tileMap);
```

### `addTile(layer, symbol, x = 0, y = 0)`: Pixalo
Adds a tile to the specified layer at given coordinates.

| Name | Type | Default |
|------|------|---------|
| layer | String | - |
| symbol | String | - |
| x | Number | 0 |
| y | Number | 0 |

**Usage Examples:**
```javascript
// Add grass tile at position (5, 3)
pixalo.addTile('ground', 'grass', 5, 3);

// Add tile at origin
pixalo.addTile('background', 'sky');
```

### `exportTileMap(layer)`: Object
Exports tile map data for specified layer or all layers.

| Name | Type | Default |
|------|------|---------|
| layer | String | - |

**Usage Examples:**
```javascript
// Export specific layer
const groundData = pixalo.exportTileMap('ground');

// Export all layers
const allData = pixalo.exportTileMap();
```

---

## Particle System

### `createEmitter(id, config)`: Object
Creates a particle emitter with specified configuration.

| Name | Type | Default |
|------|------|---------|
| id | String | - |
| config | Object | - |

**Usage Examples:**
```javascript
const explosion = pixalo.createEmitter('explosion', {
    x: 200, y: 150,
    particleCount: 50,
    speed: { min: 100, max: 300 },
    life: 2000,
    color: '#ff6600'
});

// Start emitting
explosion.start();
```

---

## Screenshot System

### `shot(options = {})`: Object | Promise<Object>
Takes a screenshot of the current canvas state.

| Name | Type | Default |
|------|------|---------|
| options | Object | {} |

**Options Object Properties:**
- `format`: String ('png', 'jpeg', 'webp') - Default: 'png'
- `quality`: Number (0-1) - Default: 1.0
- `backgroundColor`: String - Default: engine background
- `download`: Boolean - Default: false
- `filename`: String - Default: auto-generated

**Usage Examples:**
```javascript
// Simple screenshot
const screenshot = pixalo.shot();
console.log(screenshot.dataURL);

// High quality JPEG with download
pixalo.shot({
    format: 'jpeg',
    quality: 0.9,
    download: true,
    filename: 'game-screenshot'
});

// Custom background
const shot = pixalo.shot({
    backgroundColor: '#000000',
    format: 'png'
});

// Clean up blob URL when done
shot.revoke();
```

---

## Worker Communication

### `workerSend(data = {}, wait_for = null, callback = null)` (async): Pixalo
Sends data to worker thread (only available in worker mode).

| Name | Type | Default |
|------|------|---------|
| data | Object | {} |
| wait_for | String | null |
| callback | Function | null |

**Usage Examples:**
```javascript
// Simple message to worker
pixalo.workerSend({
    action: 'custom_action',
    payload: { score: 100 }
});

// Send and wait for response
pixalo.workerSend({
    action: 'calculate_physics'
}, 'physics_calculated', (response) => {
    console.log('Physics calculated:', response.data);
});
```

# Constants

### Constants accessible through the Pixalo class for mathematical calculations, animations, and utility functions
- [Pixalo.Bezier]()
- [Pixalo.Ease]()
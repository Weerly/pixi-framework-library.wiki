### Example 1: Static Scene Without Game Loop

In this example, the game loop is disabled (`isTickerOn = false`), allowing the scene to operate statically:

```typescript
@Scene({
    sceneName: "StaticScene",
    config: DefaultBootConfig,
})
export class StaticScene implements GameScene {
    async loadAssets() {
        console.log("Loading static scene assets...");
    }

    async fillScene() {
        console.log("Initializing static scene...");
    }

    async startScene() {
        console.log("Starting static scene...");
    }
}
```

---

### Example 2: Scene With Default Game Loop

Here, `isTickerOn = true` enables the game loop, and default methods `state` and `gameLoop` are used:

```typescript
@Scene({
    sceneName: "DefaultLoopScene",
    config: DefaultBootConfig,
    isTickerOn: true,
})
export class DefaultLoopScene implements GameScene, SceneLoopHandler {
    state(delta: Ticker): void {
        console.log("Updating scene state:", delta);
    }

    gameLoop(delta: Ticker): void {
        console.log("Executing main game loop:", delta);
    }

    async loadAssets() {
        console.log("Loading resources for DefaultLoopScene...");
    }

    async fillScene() {
        console.log("Initializing DefaultLoopScene...");
    }

    async startScene() {
        console.log("Starting DefaultLoopScene...");
    }
}
```

---

### Example 3: Scene With Custom Ticker Logic

This example overrides the framework's game loop logic by implementing the `setupTicker` method.

```typescript
@Scene({
    sceneName: "CustomTickerScene",
    isTickerOn: true,
})
export class CustomTickerScene implements GameScene {
    async loadAssets() {
        console.log("Loading assets for CustomTickerScene...");
    }

    async fillScene() {
        console.log("Initializing CustomTickerScene...");
    }

    async startScene() {
        console.log("Starting CustomTickerScene...");
    }

    setupTicker(ticker: any): void {
        ticker.add(() => {
            console.log("Running custom ticker logic...");
        });
    }
}
```

---

### Example 4: Scene With Customized `stateFunction` and `gameLoopFunction`

Using custom state and game loop methods defined in the scene decorator:

```typescript
@Scene({
    sceneName: "CustomLoopScene",
    config: DefaultBootConfig,
    isTickerOn: true,
    stateFunction: "customState",
    gameLoopFunction: "customLoop",
})
export class CustomLoopScene implements GameScene, SceneLoopHandler {
    state = (delta: Ticker) => void 

    customState(delta: Ticker): void {
        console.log("Executing custom state logic:", delta);
    }

    customLoop(delta: Ticker): void {
        console.log("Executing custom game loop logic:", delta);
    }

    async loadAssets() {
        console.log("Loading resources for CustomLoopScene...");
    }

    async fillScene() {
        console.log("Initializing objects for CustomLoopScene...");
    }

    async startScene() {
        console.log("Starting CustomLoopScene...");
    }
}
```
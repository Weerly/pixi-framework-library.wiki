Game scenes are the core building blocks of your game logic. Each scene must implement specific interfaces, can be configured via a decorator, and optionally utilize a game loop (`ticker`).

---

### Overview of Game Scene Behavior

1. **Every scene must implement the `GameScene` interface.**
2. If the game loop (`ticker`) is enabled (`isTickerOn = true`):
    - The scene should implement the `SceneLoopHandler` interface.
    - It must also include the `state(delta: Ticker): void` method, which handles state management.
3. If the `setupTicker` method is defined:
    - It takes over the logic of the game loop, and implementing the `SceneLoopHandler` becomes optional.
4. If no custom ticker logic is provided (`stateFunction`, `gameLoopFunction`, or `setupTicker`), the framework will use default methods for state and game loop.

---

### Required Interfaces

#### 1. `GameScene`

All scenes are required to implement the `GameScene` interface. It provides basic methods for initializing the scene's resources, objects, and startup logic.

```typescript
export interface GameScene {
    loadAssets(): Promise<void>;  // Loads scene resources (e.g., images, sounds)
    fillScene(): Promise<void>;  // Sets up objects within the scene
    startScene(): Promise<void>; // Executes logic when the scene starts
}
```

#### 2. `SceneLoopHandler`

This optional interface is required if `isTickerOn = true` and no `setupTicker` method is present. It handles the game loop and includes the required `state` method.

```typescript
export interface SceneLoopHandler {
    state(delta: Ticker): void;   // Updates the scene's state on each frame
    gameLoop?(delta: Ticker): void; // Main game loop logic (optional, called each frame)
    play?(): void;                 // Called once before the game loop starts (optional)
}
```

---

### Scene Decorator: Parameters

The `@Scene` decorator configures each scene and determines how the game loop behaves:

```typescript
@sceneContainer({
    sceneName: string,                      // Name used for scene identification
    config: Partial<ApplicationOptions>,    // Optional custom configuration
    isTickerOn?: boolean,                   // Enables/disables the ticker (default: false)
    stateFunction?: string,                 // Name of the state method (if isTickerOn = true)
    gameLoopFunction?: string,              // Name of the game loop method (if isTickerOn = true)
})
```

---

### Behavior Breakdown: Based on `isTickerOn`

1. **`isTickerOn = false`**:
    - No game loop is executed for this scene.
    - Only the `GameScene` methods (`loadAssets`, `fillScene`, `startScene`) are called.

2. **`isTickerOn = true`**:
    - A game loop (`ticker`) will run during the scene's lifecycle.
    - Depending on the implemented logic:
      | **Condition**                       | **Behavior**                                                  |
      |-------------------------------------|---------------------------------------------------------------|
      | `setupTicker` implemented           | Overrides all other game loop logic.                         |
      | `stateFunction` and `gameLoopFunction` defined | Executes the custom logic defined in these functions.        |
      | Default case                        | Uses `state: (delta) => void` and `gameLoop(delta: Ticker)` if defined. |

---

## Game Loop Priority (Summary)

| **Condition**                       | **Executed Behavior**                                          |
|-------------------------------------|----------------------------------------------------------------|
| `setupTicker` implemented           | Only `setupTicker` logic is executed.                         |
| `stateFunction` and `gameLoopFunction` defined | Custom methods from the decorator are executed.              |
| Default (`SceneLoopHandler`) behavior | Default `state` + `gameLoop` methods are executed.            |


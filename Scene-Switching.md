# Scene Switching

Scene switching is a core functionality of the framework that allows smooth transitions between different scenes during the game's lifecycle. This mechanism enables developers to change scenes dynamically based on user interaction, game state, or other triggers.

---

## How Scene Switching Works

1. Each scene is identified by its **`sceneName`** property, defined in the `@Scene` decorator.
2. The framework includes built-in functionality for dynamically loading and transitioning between scenes.
3. Scene switching is typically achieved using the `SceneManager`, a helper service that manages active and inactive scenes.

---

## SceneMapper Methods

The `SceneMapper ` provides the following key methods for handling scene switches:

### `NavigateToScene(sceneName: string): void`

- **Description**: This method switches the current active scene to a new one by its name.
- **Behavior**:
   - The current scene is unloaded (its resources are optionally cleaned up).
   - The requested scene is loaded and initialized.
   - If the scene cannot be found, an error is logged.
- **Parameters**:
   - `sceneName`: The name of the scene to switch to (must correspond to a mapped scene in the `sceneMapper`).

### `ReloadScene(): void`

- **Description**: This method reloads the currently active scene.
- **Behavior**:
   - The current scene is completely reset (resources are reloaded, objects re-initialized).
   - This functionality is useful for restarting levels or resetting the game state.

---

## Scene Lifecycle During Switching

When switching between scenes, the framework automatically manages their lifecycle. The general steps are:

1. **Unloading the Current Scene**:
   - The current scene’s objects and resources are cleaned up.
   - Custom logic for cleanup can be added in the `startScene` or `fillScene` methods.

2. **Loading the New Scene**:
   - The requested scene is located based on its `sceneName`.
   - Resources are loaded by calling the `loadAssets` method of the new scene.
   - Scene objects are initialized using the `fillScene` method.

3. **Starting the New Scene**:
   - The `startScene` method of the new scene is called to finalize the transition.
   - If the new scene has `isTickerOn = true`, the game loop (`ticker`) begins running automatically.

---

## Example: Switching Between Scenes

Here’s an example of switching from one scene to another using the `SceneManager`:

### Scene 1: Initial Scene

```typescript
@sceneContainer({
    sceneName: "Scene1",
    config: DefaultBootConfig,
    isTickerOn: false, // optional, isTickerOn is false by default
})
export class Scene1 implements GameScene {
    async loadAssets() {
        console.log("Loading assets for Scene1...");
    }

    async fillScene() {
        console.log("Initializing Scene1 objects...");
    }

    async startScene() {
        console.log("Scene1 started.");
        // Triggering scene switch after 3 seconds
        setTimeout(() => {
            NavigateToScene("Scene2");
        }, 3000);
    }
}
```

---

### Scene 2: Target Scene

```typescript
@sceneContainer({
    sceneName: "Scene2",
    config: DefaultBootConfig,
    isTickerOn: true,
})
export class Scene2 implements GameScene, SceneLoopHandler {
    state(delta: Ticker): void {
        console.log("Updating state for Scene2", delta);
    }

    gameLoop(delta: Ticker): void {
        console.log("Executing game loop for Scene2", delta);
    }

    async loadAssets() {
        console.log("Loading assets for Scene2...");
    }

    async fillScene() {
        console.log("Setting up objects for Scene2...");
    }

    async startScene() {
        console.log("Scene2 started!");
    }
}
```

---
# Scene Reloading

## Scene reloading is used to refresh or reload the current scene in an application

## Example: Reloading the Current Scene

The following example shows a restart mechanism where the same scene is reloaded upon user interaction (e.g., pressing a restart button):

```typescript
@sceneContainer({
    sceneName: "GameLevel",
    config: DefaultBootConfig,
    isTickerOn: true,
})
export class GameLevel implements GameScene, SceneLoopHandler {
    state(delta: Ticker): void {
        console.log("Updating game state:", delta);
    }

    gameLoop(delta: Ticker): void {
        console.log("Executing game loop:", delta);
    }

    play(delta: Ticker): void {
     this.restartLevel();
    } 

    async loadAssets() {
        console.log("Loading level assets...");
    }

    async fillScene() {
        console.log("Initializing game level...");
    }

    async startScene() {
        console.log("Game level started!");
    }

    restartLevel() {
        ReloadScene(); // Reloading the current scene
    }
}
```

---

## Scene Switching: Key Features

| **Feature**                   | **Behavior**                                                                 |
|-------------------------------|-------------------------------------------------------------------------------|
| `NavigateToScene`             | Transitions to another scene by `sceneName`, cleaning up the previous scene. |
| `ReloadScene`                 | Reloads the current scene, completely resetting its state.                   |
| Automatic Resource Management | Assets of the previous scene are unloaded during the transition.             |
| Seamless Integration          | New scenes are initialized and started transparently after transition.       |

---

## Best Practices for Scene Switching

1. **Scene Cleanup**:
   - Implement custom cleanup logic (if needed) inside the `startScene` or `fillScene` methods of the current scene before transitioning.

2. **Transition Animations**:
   - Pair scene switching with animations or delays for smoother transitions (e.g., fade-out, fade-in).

3. **Error Handling**:
   - Ensure all scene names provided to `SceneManager.switchTo()` are correctly mapped in the `sceneMapper`.

4. **State Preservation**:
   - If a scene restart is needed but specific data must persist (e.g., player stats), consider manually saving and restoring state.

---

## Conclusion

The framework's **scene switching** mechanism provides robust tools for transitioning between scenes, restarting levels, and managing scene lifecycles efficiently. By leveraging scenes' `sceneName` properties and the helper methods from `SceneManager`, you can create smooth, dynamic gameplay flows.

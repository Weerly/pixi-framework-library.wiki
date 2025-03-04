## Home

Welcome to the **Pixi-Framework** GitHub Wiki! This framework is designed to simplify multi-scene game development in PixiJS by providing an easy-to-use wrapper.

### Pages:
- [[Installation](https://chatgpt.com/c/Installation)](./Installation)
- [[Framework Setup](https://chatgpt.com/c/Framework-Setup)](./Framework-Setup)
- [[Game Scene Structure](https://chatgpt.com/c/Game-Scene-Structure)](./Game-Scene-Structure)
- [[Scene Switching and Reloading](https://chatgpt.com/c/Scene-Switching-and-Reloading)](./Scene-Switching-and-Reloading)

---

## Installation

To install Pixi-Framework, run the following command:

```sh
npm install @weerly_3/pixi-framework
```

Or using yarn:

```sh
yarn add @weerly_3/pixi-framework
```

---

## Framework Setup

### Module Configuration

```typescript
import { Module } from "@weerly_3/pixi-framework/helpers/decorators";
import { DefaultBootConfig } from "@weerly_3/pixi-framework/boot/default-boot-config";
import { SceneMapper } from "@weerly_3/pixi-framework/boot/scene-mapper";
import { Scene1 } from "../scenes/Scene1";
import { Scene2 } from "../scenes/Scene2";

const sceneMappings: SceneMapper<any>[] = [
    { sceneName: "Scene 1", scene: Scene1 },
    { sceneName: "Scene 2", scene: Scene2 },
];

@Module({
    startScene: "Scene 1",
    appConfiguration: DefaultBootConfig,
    sceneMapper: sceneMappings,
})
export class GameModule {}
```

### Entry Point

```typescript
import { GameModule } from "./modules/GameModule";
import { GameLoader } from "@weerly_3/pixi-framework/boot";

GameLoader(GameModule).then(() => {
    console.log("Game successfully loaded!");
});
```

---

## Game Scene Structure

Game scenes are the core building blocks of your game logic. Each scene must implement specific interfaces and can be configured via a decorator.

### `GameScene` Interface

```typescript
export interface GameScene {
    loadAssets(): Promise<void>;  // Loads scene resources (e.g., images, sounds)
    fillScene(): Promise<void>;  // Sets up objects within the scene
    startScene(): Promise<void>; // Executes logic when the scene starts
}
```

### `SceneLoopHandler` Interface

This interface is required if `isTickerOn = true` and no `setupTicker` method is present. It handles the game loop.

```typescript
export interface SceneLoopHandler {
    state(delta: Ticker): void;   // Updates the scene's state on each frame
    gameLoop?(delta: Ticker): void; // Main game loop logic (optional, called each frame)
    play?(): void;                 // Called once before the game loop starts (optional)
}
```

### Scene Configuration Decorator

The `@Scene` decorator configures each scene and determines how the game loop behaves:

```typescript
@Scene({
    sceneName: "ExampleScene",
    config: DefaultBootConfig,
    isTickerOn: true,
})
export class ExampleScene implements GameScene, SceneLoopHandler {
    async loadAssets() {
        console.log("Loading assets...");
    }

    async fillScene() {
        console.log("Initializing objects...");
    }

    async startScene() {
        console.log("Scene started!");
    }

    state(delta: Ticker): void {
        console.log("Updating scene state:", delta);
    }

    gameLoop(delta: Ticker): void {
        console.log("Executing game loop:", delta);
    }
}
```

---

## Scene Switching and Reloading

### `NavigateToScene(sceneName: string): void`
Switches to a new active scene.

### `ReloadScene(): void`
Reloads the current scene.

Example:

```typescript
@Scene({ sceneName: "Scene1" })
export class Scene1 implements GameScene {
    async startScene() {
        setTimeout(() => {
            NavigateToScene("Scene2");
        }, 3000);
    }
}
```

### Scene Reload Example

```typescript
@Scene({ sceneName: "GameLevel", isTickerOn: true })
export class GameLevel implements GameScene, SceneLoopHandler {
    state(delta: Ticker): void {
        console.log("Updating game state:", delta);
    }

    restartLevel() {
        ReloadScene();
    }
}
```

---

## Conclusion

Pixi-Framework simplifies scene management in PixiJS, allowing easy scene transitions and game loop management. If you have any questions or issues, feel free to contribute or open an issue on GitHub!

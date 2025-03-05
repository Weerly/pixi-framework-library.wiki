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

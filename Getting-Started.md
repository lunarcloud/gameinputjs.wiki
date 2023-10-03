**Work in progress**

We provide `Vector2`, `DetectedBrowser` and `DetectedOS` as exports. We use those internally, and think you might find it useful.

Button names are listed here `GamepadMappingKeys`.

You'll need at minimum: 
```js
import { GameInput } from './gameinput.js'

const gameInput = new GameInput()
```
At most: 
```js
import { GameInput, GamepadMappingKeys, Vector2, DetectedBrowser, DetectedOS } from './gameinput.js'

const gameInput = new GameInput()
```
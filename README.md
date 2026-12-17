# xReels Vertical Text Layout

Dependency-free JavaScript for arranging titles and multiline text on a 1080 × 1920 video frame. The two modules are extracted from xReels, where shared layout rules help keep the browser preview and the rendered overlay consistent.

- `hook-position.mjs`: wrap a short title, calculate its position, and select its plate style.
- `scenario-layout.mjs`: wrap paragraphs, fit the text to a frame, and compute bounding boxes. The preview uses approximate font measurements; the fitting routine accepts a custom measurement function.

Both files are native ES modules. No service account, assets, renderer, or install step is needed. They calculate layout; drawing or encoding the overlay is up to the caller.

```js
import { wrapPlateLines } from './hook-position.mjs';
import { layoutScenarioPreview } from './scenario-layout.mjs';

const titleLines = wrapPlateLines('A clear opening line for a short video');
const layout = layoutScenarioPreview(['First paragraph', 'Second paragraph']);
console.log(titleLines, layout.blocks);
```

Report reproducible layout issues in GitHub Issues with a synthetic text sample and the expected result. The xReels application is not part of this repository.

Released under the [MIT License](./LICENSE).

# API and integration examples

Preview package: `@patternity/micromascot@0.1.0`.
Verified engine source: `9267f75ca956ea018bcf593499a0fb322d0cbf72`.
The original integration tarball SHA-256 is
`d5dd588bc5a20175c8bd8f18f2242aa05993a23604d28063a41563d99033c1a6`.
Compare the digest to an authorized artifact. A rebuild may have different
package metadata and must be reviewed on its own merits.

With an authorized local package, verify with `sha256sum <artifact>` and
install with `npm install --ignore-scripts <artifact>`. After approval
and availability of a published identical version, use the public package
version and the target's pinned lockfile workflow.

```ts
import { MascotEngine, runner, peekaboo, headingVisitor } from '@patternity/micromascot';

const engine = new MascotEngine({
  spawnInterval: [30000, 180000], maxActiveEvents: 1, pointerRadius: 24,
});
engine.registerMascot('sprout', originalSvgDefinition);
engine.registerBehavior('run', runner());
engine.registerBehavior('peek', peekaboo());
engine.registerBehavior('visit', headingVisitor());
engine.registerHabitat({
  id: 'rail', element: approvedRail, type: 'horizontal-path', behaviors: ['run'],
});
engine.start();
const preview = engine.trigger({ habitat: 'rail', behavior: 'run' });
if (preview) await preview.finished;
// Call engine.destroy() from the framework's unmount path.
```

Create one instance per owned surface. Use React effect cleanup, Vue unmount
or Svelte onMount cleanup; use explicit setup/disposal in a vanilla module.
Never start the scheduler during server-side rendering. Use an application
 development-only preview to trigger individual allowed habitats.

A custom behavior can declare `habitats`, `requires`, `weight` and
`eligible` and provide an asynchronous `run(ctx)`. Use `ctx.place(point)`,
`ctx.move(points, {duration})`, `ctx.pose(name)` and `ctx.wait(ms)`. Use
local coordinates relative to `ctx.area`. Mount artwork through a fresh
SVG factory with intrinsic width and height. Guard any external task with
`ctx.signal`. Let the engine remove layers and cancel managed effects.

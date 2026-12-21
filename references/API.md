# API and integration examples

Install the exact public release with `npm install --save-exact @patternity/micromascot@0.1.0` and retain the lockfile. Compare `npm view @patternity/micromascot@0.1.0 dist.integrity` with the lockfile. The published tarball SHA-256 is `d5dd588bc5a20175c8bd8f18f2242aa05993a23604d28063a41563d99033c1a6` and its [engine source revision](https://github.com/Patternity/MicroMascot/commit/9267f75ca956ea018bcf593499a0fb322d0cbf72) is GitHub-verified. Use a bundler or serve the ESM distribution through a development server. The package exports ESM and TypeScript declarations. Import works on the server, but mounting and animation require a browser with SVG and Web Animations.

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

## Character and geometry contracts

Return a new SVG from `render(document)` each time. Set a viewBox and preserve a
readable silhouette at the rendered width and height in pixels. Optional
`scale` adjusts size, and `facing` declares the artwork orientation. A pose
contains Web Animation `keyframes`, `timing`, and an optional `selector` for a
specific part. Built-ins can move mascots with no poses. Add `run`, `walk` and
`wave` poses where they suit the character. A custom behavior with a `requires`
array participates only if the mascot supplies those poses.

Register a connected element, habitat type and explicit behavior IDs. Use
`horizontal-path`, `button-hideout`, `heading` or `decorative-region`; a custom
type can supply a `geometry(anchor, size)` resolver. Return viewport-space
`{ left, top, width, height }` or `undefined` when the shape cannot fit. Behavior points are local to
that region, whose width and height are exposed as `ctx.area`. Leave clearance
from functional content and check at each breakpoint. A heading rectangle
does not describe surrounding text clearance. At narrow widths use a separate
decorative ledge as the heading anchor or disable the habitat when its
viewport bounds intersect actual content. Runner crosses the rail
and exits, Peekaboo clips emergence at a control edge, and Heading Visitor
travels across the space above a heading. Use `runner({ duration })`,
`peekaboo({ hold })` and `headingVisitor({ hold })` to tune timing.

A custom decorative-region activity can place the mascot within a previously
approved region, wait, then let the engine remove it:

```ts
engine.registerBehavior('rest', {
  habitats: ['decorative-region'],
  async run(ctx) {
    ctx.place({ x: (ctx.area.width - ctx.size.width) / 2, y: 0 });
    await ctx.wait(300);
  },
});
```

Use a manually triggered event to inspect one behavior and await
`event.finished`. Use `event.cancel()` or `engine.cancelAll()` to end active
events. The scheduler uses a random interval (30–180 seconds by default),
a default limit of one active event, and avoids immediate repetition when
alternatives exist. It considers visibility, fit, focus, motion preference,
and recent scrolling. Inject `random` for repeatable tests. Pause/resume for
temporary suspension. On route disposal or unmount call `destroy()` and
recreate on the next mount. Instances have independent state. Build
framework adaptations around existing mount and teardown hooks.

## Runnable example and framework adaptation

Copy [vanilla.html](../examples/vanilla.html) into a new disposable directory.
Run `npm init -y` and `npm install --ignore-scripts --save-exact @patternity/micromascot@0.1.0`.
Serve that directory locally with `python3 -m http.server 8000 --bind 127.0.0.1`
and open `http://127.0.0.1:8000/vanilla.html`. Use **Preview runner** and
**Remove visitors**. The browser resolves the ESM file from the pinned
dependency.

For a bundled app, import from `@patternity/micromascot` and adapt the mount
as follows. These are framework mappings rather than separately verified
framework examples.

| Framework | Initialize | Dispose |
| --- | --- | --- |
| React | `useEffect`, scoped to stable mounted refs and route or feature | Return a cleanup calling `engine.destroy()` |
| Vue | `onMounted` with template refs | Call `destroy()` in `onBeforeUnmount` |
| Svelte | Synchronous `onMount` callback with bound elements | Return a cleanup calling `engine.destroy()` |

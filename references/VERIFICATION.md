# Verification and troubleshooting

## Acceptance checks

- Trigger Runner, Peekaboo and Heading Visitor individually. Inspect the
  walk plane, emergence clipping, heading clearance and retreat.
- Record a rectangle before and during an event and check document scroll
  dimensions. Click and focus the real control behind a decorative edge.
- Scroll, change viewport, remove one habitat, enable reduced motion,
  cancel an event and navigate away. Repeat mount and disposal. Confirm
  that timers, observers, layers and animations stop. Test compact widths.
- Inject a deterministic random function and use a fake clock for
  scheduling. Keep at least one test in a real browser so Web Animations,
  DOM geometry and roles are exercised together.
- Test SSR import separately and install a packed artifact in an isolated
  project. For performance, record environment, iteration count, bundle
  size and actual activity. Avoid claiming browser-wide compatibility
  from Chromium results.

## Observed evidence

The browser-runnable [vanilla example](../examples/vanilla.html) was tested
in Chromium with the npm release. Runner completed, and disposal removed
an active visitor and disabled its preview control.

An independent agent in a fresh consumer received this EngiScroll and the
approved Onboarding, installed 0.1.0 from npm and built a separate SVG
mascot application without the engine or EngiScrolls source. Three Chromium
scenarios passed. They exercised all three built-in behaviors, deterministic
scheduling, live button interaction, protected content at 360 px, reduced
motion, scroll and resize invalidation, explicit cancellation and repeated
route cleanup. A dedicated heading ledge and clear trailing button padding
kept the mascot out of text and control labels. The geometry guidance now
states the required bounds fields and calls for checking actual clearance.
Other browsers and the framework adaptations are unverified.

## Troubleshooting

If no event appears, inspect `engine.state`, the reduced-motion preference,
viewport bounds, scroll activity, focused controls, pointer radius and
the explicit habitat and capability matrix. Trigger one allowed behavior
with the local preview. If an event cancels during animation, compare the
current anchor with the initial rectangle and inspect route cleanup. If
art crosses content, narrow the decorative geometry or remove the habitat.

## Repeatable performance sampling

Record compressed and unpacked npm package sizes separately from the
application's production bundle delta. Capture a browser performance trace
with the same viewport and workloads with the feature disabled, idle, and
playing one event. Observe scripting, layout and animation activity.
Instrument timers, event listeners and observers before mounting if
accounting for cleanup, then compare counts after disposal and repeated
mounts. Collect geometry reads when the event resolves and on invalidation;
compare the trace rather than inferring a frame cost from an idle snapshot.

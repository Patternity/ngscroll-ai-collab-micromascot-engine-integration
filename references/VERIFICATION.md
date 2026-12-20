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

The 0.1.0 package was installed from a tarball in a fresh consumer and the
public ESM API was imported without DOM globals. Node tests checked
registries and invalid inputs. Chromium tests checked scheduling,
eligibility, cancellation, geometry invalidation, reduced motion and
three demo behaviors while preserving layout and controls. These are
automated observations in the local test environment.

## Troubleshooting

If no event appears, inspect `engine.state`, the reduced-motion preference,
viewport bounds, scroll activity, focused controls, pointer radius and
the explicit habitat and capability matrix. Trigger one allowed behavior
with the local preview. If an event cancels during animation, compare the
current anchor with the initial rectangle and inspect route cleanup. If
art crosses content, narrow the decorative geometry or remove the habitat.

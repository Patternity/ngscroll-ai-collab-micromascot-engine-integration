# Production reference and design intent

MicroMascot is a lightweight engine for living web interfaces. Design the
interface as a habitat: reserve small decorative spaces and let visits be
occasional. A persistent virtual pet or clickable assistant has its own
interaction and focus model; decorative visitors can remain transient and
pointer-transparent. This is a recommended design direction.

[EngiScrolls](https://patternity.github.io/engiscrolls/) was the first
production consumer. [PR #40](https://github.com/Patternity/engiscrolls/pull/40)
added the npm dependency and kept the existing clickable wordmark robot.
[The integration](https://github.com/Patternity/engiscrolls/blob/48e2a8aad0e4594eec43e9028dac4e335ec946f1/src/MicroBots.tsx)
defines original visitors separately, shares SVG primitives with the
wordmark robot, and registers the blueprint rail, trailing Submit edge and
free space above the hero heading. The effect destroys its engine when
leaving Human Home, including switching to Agent Mode. Mobile uses the same
geometry checks and skips habitats that do not fit. The general-purpose
engine has no knowledge of routes, mode switches, or these selectors.

[The JSON configuration](https://github.com/Patternity/engiscrolls/blob/48e2a8aad0e4594eec43e9028dac4e335ec946f1/src/microbots.config.json)
sets 13 px artwork, 35–115 second intervals, a 28 px pointer radius and
behavior timings. These settings are decisions for this application.

# Evoloom

*Evolve. Survive. Repeat.*

Guide a family of small aquatic organisms through a shared tide pool. Each generation can inherit a different body, diet and ability. Every other creature makes its own feeding, hunting and breeding decisions. The simulation is a fictional game model.

## Start playing

Open **Evoloom.html** in a desktop browser. The standalone file contains all art, fonts, game logic and the source zip. WebGL 2 is the default. Settings has a lightweight 2D option for machines with slow graphics. The game runs without a network connection. Audio starts after a user gesture.

In **Start lineage**, choose one of five goals, select a difficulty and optionally type a seed. Survive is the default. Explore lowers metabolic demand and allows protection from death. Evolve reduces food renewal and increases the frequency of disturbances. Achieving the selected objective grants a milestone and leaves the world running.

1. Swim toward a green cluster. Hold E or click within reach to eat. The food button lights up when a meal is available. Food will run out locally.
2. Use Q to reveal species names. Watch for triangle markers and a pursuit warning. Escape with Space or enter a ring of gold stones. Shelter reduces energy use and lowers the reproduction threshold.
3. Your founder starts about 12 simulation seconds from maturity. Accumulate enough energy to unlock R. A clutch costs 55% of maximum energy.
4. Choose one of three offspring. Two siblings and your former parent continue autonomously. You can also keep the parent and transfer later from Genome.
5. If your body dies, select an eligible relative. The founder's surviving descendants, including siblings and cousins, are eligible. A body you have already retired is ineligible. If no eligible heir remains, the run ends. A new seed creates a new world.

A first-generation Glassfin is a generalist grazer with a weak bite. The Sunlit Shelf favors photosynthesis, the Algae Forest provides cover and the Deep Basin has detritus, low light and less oxygen. Filter feeders absorb nearby blue plankton. Orange remains decay. Strong jaws increase metabolic costs, spines impair turning, and a heavier shell limits acceleration. Life expectancy and offspring quality also have costs.

## Controls

| Input | Action |
| --- | --- |
| WASD or arrow keys | Swim relative to the camera |
| Mouse | Aim while stationary and prioritize nearby targets |
| Left button or E | Feed or bite at close range. Hold to repeat |
| Right button or F | Rest, Curl, Veil, Spines or Charge, depending on anatomy |
| Space | Dash in the current heading |
| Q | Sensory pulse |
| R | Produce offspring |
| Tab | Inspect a rotatable creature and its genome |
| T | Pan and zoom the family tree |
| M | Open habitat conditions and a map |
| Mouse wheel | Zoom the camera or the open tree |
| Middle drag or Z and X | Rotate the view |
| Escape | Pause or close a panel |
| Backquote | Show performance, spatial and behavior diagnostics |

Use the chart icon to inspect the population history and a living representative of each species. The flask in Sandbox controls food renewal, heat, mutation magnitude, protection, speed, spawning and temporary environmental events. Time pauses in menus. Settings includes key reassignment, volume groups, high contrast, text scaling, reduced motion and alternative colors. On touchscreens use the onscreen stick and action buttons. A keyboard and mouse provide the full camera and diagnostic controls.

## Develop and build

Use Node.js 24 and npm. Install dependencies from the pinned lockfile. No credentials, external models, services or API keys are needed.

~~~sh
npm ci
npm run dev
~~~

Open the URL Vite prints. The offline HTML is a production build output. Run these commands to check TypeScript, run headless tests, build and serve the production site.

~~~sh
npm run check
npm test
npm run build
npm run preview
~~~

For browser integration tests install Playwright's Chromium or point CHROME_BIN at an installed Chromium executable. The browser test opens the built offline file and uses real input. A controlled save fixture advances a body to its last instant for the extinction test.

~~~sh
npx playwright install chromium
npm run test:browser
NO_GL=1 npm run test:browser
npm run experiment
~~~

On Windows, set environment variables with your shell before running npm. Set SHOTS to an existing directory if you want test screenshots. Tests create an isolated browser context and leave your real save alone.

## Deploy

Copy the entire generated **dist** directory to any static HTTP or HTTPS host. Keep its assets directory and serve index.html as the entry point. Paths are relative, so hosting in a subdirectory works. The single-file alternative is dist/Evoloom.html. Its download includes the source code. Opening the split dist/index.html directly from a filesystem can fail because browsers restrict local JavaScript modules.

The hosted page uses no online services once loaded. Saves are local to each browser and origin. Moving between a hosted copy and a file, or renaming a local file, may change where the browser stores data. Use Pause → Save files & source code → Export world before switching. Import from Settings or the pause menu. Export first if you want to keep your existing run.

## Source layout

| File | Responsibility |
| --- | --- |
| index.html, src/ui.css | Full-screen surfaces, title, HUD, panels and responsive styling |
| src/main.ts | Fixed-step loop, input, screen transitions, save slots, archive, controls and inspection |
| src/interface.ts | Shared controls, map, population plots and the small title-screen shoal |
| src/world.ts | Serializable ecology, AI, combat, metabolism, succession and objectives |
| src/genetics.ts | Normalized genome, mutation, body parameters, diet allocation and trade-offs |
| src/habitat.ts | Seeded positions, lobed boundary, environmental fields and spatial buckets |
| src/anatomy.ts | Parametric indexed creature geometry and swim shaders |
| src/reef.ts | Terrain, procedural caustics, instanced vegetation, rocks and shelters |
| src/render.ts | Three.js camera, GPU resources, effects, previews and 2D fallback |
| src/sound.ts | Web Audio synthesis and separate mix controls |
| public/ | Original menu illustration, emblem and dependency notices |
| scripts/ | Source packaging and portable single-file build |
| tests/ | Node tests, Playwright integration and paired ecosystem runs |
| package.json, package-lock.json, tsconfig.json, vite.config.ts | Dependencies, compiler and build configuration |

## Simulation design

The headless World class runs independently of Three.js, DOM, audio and wall time. Each tick is 1/30 second. AI decisions are staggered across eight ticks. Physiology updates five times a second, resource renewal and event timing once per second, and population history every five seconds. Rendering uses requestAnimationFrame. Catch-up is bounded after slow frames. Background windows pause and save.

Each mobile organism has 24 bounded genetic values. Diet components sum to one. A single phenotype function computes body radius, acceleration, turning, health, reserves, metabolism, damage, resistance, perception, maturity and lifespan. Founder templates seed variation. Descendants inherit their parent's current genome, with bounded random changes and occasional larger jumps. The player selects among three additional directed variations. Autonomous reproduction applies no directed improvements.

Spatial buckets restrict sensory queries to nearby organisms and food. Agents score feeding, fleeing, prey, relatives, shelter and environmental gradients. Hunger gates hunting. Cover and camouflage limit detection. A bite has a windup, reach, facing requirement, cooldown and energy cost. Attack direction, growth, defense, recoil and spines influence the outcome. Herbivores need finite patches, predators need kills, and scavengers can find detritus and remains. Immature animals grow and have different energy reserves. No code replenishes a lost population automatically.

Lineage identity follows descent. The species registry separately groups observable forms. The game can split a new group after at least three consecutive generations of divergence and at least four similar divergent members. It uses normalized root-mean-square genome distance. This is a gameplay convention, not a biological species definition. Sandbox introductions explicitly create new individuals. The 205-body cap reserves space for a player clutch. At high density this safety limit can constrain population trends.

The 3D camera follows a horizontal movement plane. Repeated scenery uses instanced meshes. Creature geometry is cached, animated in the vertex shader and disposed when the individual dies or the world changes. Sustained slow frames reduce internal 3D resolution in low and balanced quality. High preserves resolution. The fallback uses a simpler projection. The illustrated title background is static artwork with independently animated motes and organisms sampled from a separate simulation.

## Reproducibility and experiments

The version 1 JSON snapshot stores seed, PRNG state, clock, animals, resources, environmental state, histories, metrics and objectives. Loading validates the state and regenerates derived statistics and spatial indexes. Preferences and recent archive summaries stay in separate local records. Autosave requests an idle callback about every 32 simulation seconds. A synchronous fallback is used on page exit and where idle callbacks are unavailable.

The same seed and tick-by-tick inputs reproduce outcomes in the same runtime. Cross-engine floating point, frame pacing and real-time input timing may differ. The visual effects and synthesized sound are outside the reproducible state. Ecosystem → Export data gives JSON for population, trait and species histories. This is distinct from exporting a complete save.

The experiment runs the same three seeds at normal and 17% food regrowth for 9,000 ticks each. The stationary founder is protected so all runs reach five simulated minutes. All other organisms follow normal rules. Recorded counts include that founder.

| Seed | Regrowth | Living | Hunters | Mean armor | Births | Deaths |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 89 | Normal | 201 | 32 | 43.7% | 355 | 281 |
| 89 | 17% | 107 | 65 | 25.1% | 352 | 372 |
| 711 | Normal | 202 | 46 | 40.2% | 393 | 318 |
| 711 | 17% | 150 | 52 | 18.3% | 374 | 351 |
| 2851 | Normal | 201 | 41 | 33.2% | 374 | 300 |
| 2851 | 17% | 51 | 50 | 26.4% | 318 | 394 |

All three low-food populations ended smaller. Means combine changes in species abundance with within-lineage inheritance. These runs cannot separate the two effects. The headless Node 24 runs averaged 0.34–0.48 ms per simulation tick in the development environment. This timing excludes graphics and browser work. Use the diagnostic overlay for local frame timing.

## Release limits

- There are three connected habitats, two modes and single-parent inheritance. The later habitat list, sexual reproduction, a laboratory editor, daily challenges and multiplayer are outside this release.
- The model uses simplified environmental fields, broad food types, local decision scores and a plane of motion. Rocks and fronds are scenery. Shelter is a separate gameplay area. No real biological predictions should be drawn from these experiments.
- The family tree covers the founder’s lineage. The archive keeps the most recent record for up to eight distinct seeds, with selected traits, species and up to 65 significant births per run. It is not an unlimited museum or a tree image exporter. Population samples retain one hour.
- One active save is kept. Local storage quotas, private browsing or file URL policies can prevent persistence. Exporting JSON is the portable backup. On very long games, local serialization can cause a short pause.
- Headless Chromium uses software graphics here. A sustained 60 FPS on consumer GPUs has not been verified. Performance varies with visible population, pixel density, quality setting and browser. Use lightweight 2D if the 3D view is too slow.
- Audio, touch controls and color preferences warrant hands-on testing on the intended devices. The browser test covers the main desktop loop.

Third-party notices are included in public/Notices.txt.

## Verification record

The packaged game passed the Playwright desktop loop in Chromium with WebGL 2 via SwiftShader and separately with WebGL disabled. The test exercised feeding, movement, genome inspection, pause, save and reload, hatching, taking control of a child, map, tree, a forced extinction, restart and Sandbox. No console errors were observed. A 1360 × 810 software WebGL diagnostic sample reported 6 FPS, 30 simulation ticks per second, 26 draws and 151,612 triangles for 125 creatures in the world. A separate 2D sample reported 37 FPS and 30 ticks per second. These are brief readings from different live scenes, not sustained benchmarks. The three-seed experiment above measures simulation time separately.

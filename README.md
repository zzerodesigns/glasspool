# Glasspool

**Native Three.js `r136.0` GPU Water Simulation**

A self-contained, single-file WebGL water and caustics simulation built natively on **Three.js `r136.0`** (`index.html`). All HTML, CSS, JavaScript, and GLSL shaders live inside one portable file with zero build steps or external asset dependencies.

## Inspiration

This project was inspired by reverse-engineering and adapting the visual techniques of Anderson Mancini's *Realistic Three.js Water* demo (itself an evolution of Evan Wallace's classic *WebGL Water* heightfield simulation). Rather than relying on React Three Fiber, external HDRI/texture files, or modern Three.js features (`MeshPhysicalMaterial` `transmission`, `SpotLight.map`, ES module import maps), those core techniques were rebuilt from the ground up to run natively in Three.js `r136.0` with consistent visuals across desktop and Android mobile Chromium browsers.

## Intended Purpose

This simulation was designed as a **drop-in water level module** for an existing single-file Three.js `r136.0` game (`v49.6.0.html` / Neon Blade). Upgrading Three.js beyond `r149` drops the global UMD `three.min.js` build and alters `outputEncoding` and light intensity units, while `transmission: 1` hides `transparent: true` custom game shaders underneath the water surface. `NativeWaterSimulation` and `applyProjectedCaustics` solve those constraints natively in `r136.0` so the water system can be integrated directly into legacy single-file engines without breaking existing lighting, fog, or rendering pipelines.

## Interactive Controls

- **Move pointer / drag on water:** Injects interpolated cosine ripple drops along the cursor or touch path via analytical `Ray.intersectPlane` intersection (`pointermove`).
- **Click / tap water:** Creates a stronger localized splash (`pointerdown`).
- **Drag to orbit / scroll or pinch to zoom:** Orbit around the `4 × 4` pool (`OrbitControls` with damping, distance clamped between `1.1` and `7.5`).
- **Zoom below the water surface to dive:** Moving the camera beneath `waterLevel` (`-0.25`) inside the pool smoothly ramps up underwater `FogExp2` over `0.25` world units, hides the sky dome once normalized dive depth reaches `depthBelow >= 0.25`, and switches the water shader's back-face pass to render **Snell's window** and **total internal reflection (TIR)**.
- **Autonomous scene activity:** A submerged torus-knot swimmer orbits the pool, casts shadows, receives caustics, and splashes whenever it rises above `y = -0.58`, alongside six initial ripples and ambient raindrops every `1200 ms`.

## Key Technical Features

- **Ping-Pong `FloatType` Heightfield (`256 × 256`):** Swaps `rtA` and `rtB` render targets on a fixed `1/185 s` timestep accumulator to solve the 4-neighbor 2D wave equation (`r` = height, `g` = velocity, `ba` = Sobel gradient normals), with an idle `activeTimer` (`10.0 s`) that sleeps simulation passes when calm.
- **Adaptive `HalfFloatType` Refraction (`refractionRT`):** Captures the underwater scene once per frame with `water.mesh` hidden and `shadowMap.autoUpdate = false` (skipping duplicate shadow rendering) at `0.65×` scale on desktop and `0.85×` scale below `768px` width. The water fragment shader applies RGB-dispersed UV distortion with rational border-compression clamping (`clampRefractUv`) and near-camera fade (`nearFade`).
- **Projected Chromatic Caustics (`512 × 512`):** Computes bicubic-filtered RGB-dispersed caustics into `causticRT` and injects world-space projection along `sunDir` into standard materials (`wallTileMat`, `floorMat`, `swimmerMat`) via `onBeforeCompile` (`reflectedLight.directDiffuse` and `reflectedLight.indirectDiffuse`), automatically respecting `DirectionalLight` shadows with no extra lights.
- **Procedural HDR Sky, Clouds & IBL (`SKY_COMMON_GLSL`):** Generates a sky gradient, 5-octave FBM clouds, and sun disc shared across the sky dome, a one-time `PMREMGenerator` environment map, and per-pixel Fresnel reflections on the water surface.
- **Procedural PBR Pool Tiles:** Generates `256 × 256` canvas color, roughness, and beveled-grout normal maps for the pool walls (`3 × 1.5` repeat) and floor (`3 × 3` repeat).
- **Android Mobile WebGL Compatibility:** Uses explicit `uniform highp sampler2D` declarations to prevent 8-bit `lowp` sampler quantization on ARM Mali GPUs, packs `causticRT` into `UnsignedByteType` (`* 0.2` / `* 5.0`) so hardware `LinearFilter` is universally valid, provides a `MANUAL_WATER_FILTER` 4-tap GLSL bilinear fallback when `OES_texture_float_linear` is absent, uses a trig-free polynomial `skyHash`, smooths `normalMat` gradients near zero, and locks browser touch gestures with `touch-action: none`.

## Static Deployment

`index.html` loads `three@0.136.0` (`three.min.js` and `OrbitControls.js`) directly from `unpkg.com` with no bundler or build step required. You can open `index.html` directly via a local static server or deploy the repository root as-is on **GitHub Pages**.

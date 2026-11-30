# Glasspool — Engineering Devlog

A chronological record of the reverse engineering, architecture shifts, bug diagnostics, and visual tuning behind the **Glasspool** Three.js `r136.0` native GPU water simulation in `index.html`.

---

## 1. Reverse-Engineering Target & Initial Prototype (`v1`)

Inspection of Anderson Mancini's *Realistic Three.js Water* production Vite bundle (`assets/index-D-D6s_CH.js`, an R3F/PBR evolution of Evan Wallace's *WebGL Water* using PBR pool tile textures `tiles_color.jpg`, `tiles_normal.jpg`, `tiles_roughness.jpg` and Draco/KTX2-compressed models) identified three core rendering techniques:

1. **Ping-Pong FBO Heightfield (`256 × 256`):** Two `FloatType` `WebGLRenderTarget` buffers (`rtA`, `rtB`) swapped back and forth to solve a damped 2D wave equation (`r` = height around resting `0.4`, `g` = velocity, `ba` = Sobel normals).
2. **Projected Caustics via `SpotLight.map`:** A `512 × 512` chromatic aberration caustic pass assigned directly to `spotLight.map` so Three.js projects rainbow caustics and shadows onto submerged pool walls, floor, and objects automatically.
3. **Refraction via `MeshPhysicalMaterial`:** A subdivided `PlaneGeometry` using `transmission: 1.0` and an `onBeforeCompile` hook to displace vertices and recompute normals from the heightfield texture.

The first single-file prototype (`r169`, `10 × 10` pool, `128 × 128` mesh segments, `35.0` normal multiplier, `SpotLight` at `intensity: 45` with default distance decay, flat blue environment, and bilinear caustic sampling) validated the pipeline with procedural canvas tiles, an orbiting torus-knot swimmer, and `pointermove` ripples—but looked flat and washed out compared to the target.

---

## 2. Visual Fidelity Leap: HDR Sky IBL, `4 × 4` Pool & Bicubic Caustics (`v2`)

Diagnosing why the first prototype lacked crispness and contrast led to four GPU-cheap upgrades:

- **Procedural HDR Sky, Clouds & Sun (`PMREMGenerator`):** Replacing the flat blue background with a ~30-line procedural FBM cloud + HDR sun shader rendered once at startup through `PMREMGenerator.fromScene` gave Fresnel reflections high-contrast highlights at `0 ms` per-frame cost.
- **Tighter Pool & Sharper Normals:** Shrinking the pool from `10 × 10` to `4 × 4` (`160 × 160` mesh segments initially), raising the normal multiplier from `35.0` to `80.0`, and running `3` wave substeps per frame produced crisp concentric rings.
- **16-Tap Bicubic Caustics & `decay: 0` `SpotLight`:** Upgrading `causticMat` to B-spline `textureBicubic` filtering sharpened chromatic caustic filaments, while switching `SpotLight` to `decay: 0` (`intensity: 2.5–3.0`) with darker tile colors (`#535d63` / `#a1b8c8`) stopped floor blowouts.
- **Higher Grazing `ior` (`1.85–1.935`):** Boosted Fresnel grazing reflections on tilted wave crests.

---

## 3. Eliminating Pointer Lag, Restoring Wave Energy & Fixing Tile Alignment (`v3–v5`)

Side-by-side video comparisons against the target simulation exposed input bottlenecks, weak wave energy, and a floor UV mismatch:

- **Zero-Triangle Plane Raycasting (`v3`):** Calling `raycaster.intersectObject(water.mesh)` on every `pointermove` tested all **`51,200` triangles** (`160 × 160 × 2`) on the CPU, while `antialias: true` + `transmission: 1` (4× MSAA full-res buffer) doubled GPU fill-rate cost. Replacing mesh raycasting with analytical `raycaster.ray.intersectPlane(waterPlane, hitPoint)` (0 triangles), interpolating multi-step drops along fast pointer drags, setting `antialias: false`, capping DPR (`1.5`, later `1.25`), stepping back to `128 × 128` segments + `512 × 512` spotlight shadows, and adding a fixed `180 Hz` (`1/180 s`) wave accumulator eliminated input lag and frame-rate-dependent wave speeds.
- **Tighter Drops, Cloud Contrast & Water-Volume Panes (`v3`):** Shrunk drop radii (`0.04–0.06` down to `0.02–0.038`), sharpened cloud edges, brightened the lower sky hemisphere so grazing reflections didn't turn black, set `thickness: -0.15` (originally copied from the target), and added translucent `BackSide` water-volume panes along the pool walls.
- **Restoring Wave Power & Fixing the Floor Sun Hotspot (`v4`):** Dividing stroke strength by `steps` had weakened fast mouse wakes to `~0.01`; restoring `0.03–0.08` stroke injection brought back deep, wall-heaving waves. Raising `specularIntensity` (`0.2 -> 0.85`, `ior: 1.55`) un-capped `specularF90` grazing reflections on wave crests. Switching `floorMat` from `MeshStandardMaterial` (which ignored `specularIntensity` and reflected the `5.0` HDR sun disc as a bright white ball) to `MeshPhysicalMaterial({ specularIntensity: 0.15, roughness: 0.6 })` and removing `castShadow` from static pool walls cleaned up the floor glare.
- **Tile `roughnessMap` Repeat Mismatch & Bevel Normals (`v5`):** A close look at floor reflections exposed a UV bug: `floorColorTex` used `repeat(3, 3)` for square tiles, whereas `floorMat` reused `roughTex` (`repeat(3, 1.5)` from the walls), stretching rectangular grout roughness seams across square tiles. Cloning `floorRoughTex` and `floorNormalTex` at `(3, 3)` and painting 2 px beveled grout normals along each tile border fixed the alignment and broke up flat glare.

---

## 4. Diagnosing `MeshPhysicalMaterial` `transmission` & Dive Artifacts (`v5–v10`)

Zooming closely into and beneath the water surface revealed several `transmission` and shader artifacts, alongside temporary experiments that had to be stripped out:

1. **Removing Temporary Experiments (`v6`):** Ambient sine micro-waves, underwater `ior: 0.75` swapping, and an `F`-key `Fast Mode` (`transmission: 0`, `transparent: true`) added in `v5` were removed—both to match the target simulation faithfully and because swapping `ior` to `0.75` underwater caused `refract()` to hit total internal reflection (`vec3(0.0)` / `normalize(0)`) kaleidoscope streaks at grazing surface angles.
2. **Dive Shader-Recompilation Lag (`v6`):** Toggling `scene.fog` between `null` and `THREE.FogExp2` when crossing `waterLevel` forced Three.js to synchronously recompile every scene shader mid-frame. Keeping `FogExp2` attached from startup and smoothly ramping `scene.fog.density` over `0.25` units below `waterLevel` (paired with `camera.near = 0.05` and softer `opacity: 0.1` side panes) eliminated the stutter and surface seam.
3. **Screen-Border Wrapping & `onBeforeCompile` Expansion Order (`v7–v8`):** Weakening `thickness: -0.04` / `ior: 1.42` stopped screen-edge `ClampToEdge` smearing in `v6` but killed ~75% of optical wave bending. Restoring full `ior: 1.935` and `thickness: -0.15` in `v7` still left borders smeared because Three.js expands `#include <transmission_pars_fragment>` *after* `onBeforeCompile` runs, so string replacement missed the chunk. Patching `THREE.ShaderChunk.transmission_pars_fragment` directly with rational border compression in `v8` resolved edge wrapping.
4. **Near-Camera Radial Funnel Root Cause (`v9–v10`):** Zooming close to the water surface pulled the entire pool into a severe fisheye radial funnel as `ndcPos.w -> 0`. Initially masked with a camera-distance `smoothstep` (`v9`), then traced directly to **negative `thickness: -0.15`**: in Three.js's transmission shader, `refractedRayExit = position + normalize(refractionVector) * thickness` reverses rays *backward toward the camera* when `thickness < 0`. Switching to **positive `thickness: +0.15`** (`v10`) eliminated the radial funnel completely with zero extra shader math.

---

## 5. `v49.6.0.html` Compatibility Audit & Native Three.js `r136.0` Adaptation (`v11–v12`)

Before integrating the water level into the target single-file game (`v49.6.0.html` / Neon Blade), an architectural audit confirmed that upgrading Three.js beyond `r136.0` was not viable:

- Three.js discontinued the global UMD `build/three.min.js` build after `r149`/`r160`, which `v49.6.0.html` requires for classic `<script>` tags, inline `onclick` handlers, and `file://` compatibility.
- Newer releases (`r152–r165`) removed `outputEncoding = THREE.sRGBEncoding` and changed lighting attenuation/intensity units by a factor of $\pi$, breaking already-tuned theme contrast and the global `THREE.ShaderChunk.fog_fragment` proximity-dither patch (`vFogDepth < 1.0`).
- `r136.0` lacks `SpotLight.map` (introduced in `r145`), `SRGBColorSpace`, `environmentRotation`, and `backgroundBlurriness`.
- Most critically, `MeshPhysicalMaterial({ transmission: 1 })` only captures opaque meshes into its offscreen buffer—which would make `v49.6.0.html`'s `transparent: true` custom `ShaderMaterial` floor, arena walls, portals, jump pads, and 3rd-person player disappear underwater.

*(The audit also identified that the game could adopt one-time `PMREM` sky lighting and a tighter follow-cam `1024 × 1024` `dirLight` shadow frustum without using `SpotLight`, while keeping `water.mesh` excluded from `mapObjects` and `spatialGrid` raycasts.)*

### Building the Native `r136.0` Architecture

1. **Prototype 1 — Single-Pass Custom `ShaderMaterial` + `applyProjectedCaustics`:**
   - Replaced `MeshPhysicalMaterial` with a custom `ShaderMaterial` (`fog: false`, handling exponential fog in GLSL via `uFogDensity` and `uFogColor`, `Snell's window` + TIR on `BackSide`, and an `activeTimer` `10.0 s` idle FBO sleep).
   - Replaced `SpotLight.map` with `applyProjectedCaustics`, projecting world-space caustics along `uSunDir` inside `MeshStandardMaterial`'s `onBeforeCompile` (`#include <lights_fragment_end>`), multiplying `reflectedLight.directDiffuse` so caustics respect `DirectionalLight` shadows with zero extra lights.
   - Visually, this first native prototype lacked underwater refraction distortion and clipped caustics off two of the four pool walls.
2. **Prototype 2 — Half-Resolution `refractionRT` & All-4-Wall Caustics:**
   - Added a `0.5×` `HalfFloatType` `refractionRT` pass (`captureRefraction` hides `water.mesh` and sets `renderer.shadowMap.autoUpdate = false` to skip duplicate shadow-map passes). Unlike built-in `transmission`, this also refracts `transparent: true` game shaders.
   - Added RGB-dispersed UV shifts (`0.92`, `1.0`, `1.08`), rational `clampRefractUv` border compression (`[0.006, 0.994]`), `nearFade`, `#include <tonemapping_fragment>`, and `#include <encodings_fragment>`.
   - Clamped `cUv` to `[0.005, 0.995]` with `depthFade` and boosted `indirectDiffuse` caustic bounce so all four walls and the swimmer receive crisp rainbow caustics.
3. **Final `r136.0` Polish (`v12`):**
   - Toned down sky/cloud peaks (`2.25 -> 1.60` clouds, `3.2 -> 2.3` sun), `toneMappingExposure` (`1.0 -> 0.95`), and `dirLight` (`1.35 -> 1.12`), capped Fresnel (`0.03 + 0.75 * pow(...)`), and smoothed refraction UV shift (`0.14 -> 0.095`) so submerged tiles bend smoothly like liquid rather than shattering into jagged shards.
   - *(Designed the `AQUA` `80 × 80` sunken pool basin integration plan for `v49.6.0.html` before Android testing surfaced mobile driver issues.)*

---

## 6. Diagnosing & Fixing Android Chromium (ARM Mali) Rendering Bugs

Opening the `r136.0` build on Android Chromium browsers (Chrome and Brave on Pixel) revealed severe visual corruption: the water surface broke into pixelated square blocks with noisy RGB confetti speckles and glitchy lighting across the pool floor.

### Initial Partial Fixes & Misdiagnosis
1. **Missing `OES_texture_float_linear` (`MANUAL_WATER_FILTER`):** ARM Mali GPUs supported rendering to `FloatType` textures but lacked `OES_texture_float_linear`, forcing `rtA`/`rtB` to `NearestFilter`. `causticMat` stayed smooth because `textureBicubic` interpolated in GLSL, whereas `this.material` snapped to `256 × 256` texels. Injecting `#define MANUAL_WATER_FILTER` for 4-tap GLSL bilinear filtering, adding `touch-action: none`, and bumping `refractionRT` to `0.65×` improved slow swells but left heavy boiling noise.
2. **Dead End (9-Point Stencil & Refresh-Rate Throttling):** A second pass temporarily added a 9-point isotropic diagonal wave stencil (`0.05` diagonal weights), throttled `pointermove` (`35 ms`) and swimmer splashes (`0.08 s`), and raised portrait `refractionScale` (`0.85×` below `768px` width). Testing on a 60 Hz Pixel 7 confirmed refresh rate was not the culprit: waves were still broken and pool-floor lighting remained corrupted.

### Four Root-Cause GLSL ES / WebGL2 Fixes (`v1-androidfixed`)
Inspecting the shaders against mobile WebGL2 / GLSL ES rules isolated four exact bugs:

1. **`sampler2D` Defaults to `lowp` in Three.js `r136.0` Fragment Shaders:**
   - Three.js `r136.0` prepends `precision highp float;`, **not** `precision highp sampler2D;`. By GLSL ES spec, `sampler2D` defaults to `lowp`. Desktop GPUs ignore `lowp`, whereas ARM Mali quantized `FloatType` heightfields (`waterTexture`, `tWater`), `tRefraction`, and `uCausticMap` to ~8-bit steps—turning `* 95.0` wave normals into jagged static and breaking the wave solver.
   - **Fix:** Explicitly declared `uniform highp sampler2D` on every sampler across all shaders and explicitly queried `EXT_color_buffer_float` / `EXT_color_buffer_half_float`.
2. **Illegal `FloatType` + `LinearFilter` on `causticRT`:**
   - `causticRT` spread `type: THREE.FloatType` from `simOpts` while overriding `minFilter`/`magFilter` to `THREE.LinearFilter`. Without `OES_texture_float_linear`, sampling a `FloatType` texture with `LinearFilter` is texture-incomplete/undefined, corrupting the pool-bottom caustics.
   - **Fix:** Switched `causticRT` to `THREE.UnsignedByteType`, packing HDR values `* 0.2` in `causticMat` and unpacking `* 5.0` in `applyProjectedCaustics`.
3. **Hard `normalMat` Zero-Gradient Step (`abs(gx) < 0.01`):**
   - Replaced the abrupt threshold snap in `normalMat` with a continuous `smoothstep(0.0, 0.025, gLen)` blend to stop bicubic caustic overshoot glitches.
4. **`sin()` Hash Artifacts in `SKY_COMMON_GLSL`:**
   - Replaced `fract(sin(dot(p, ...)) * 43758.5453)` in `skyHash` with a trig-free polynomial hash (`fract(vec3(p.xyx) * 0.1031)`) to remove mobile reflection hash noise.

---

## 7. Restoring Full Wave Power (`v2-restoredvisuals` / Final `index.html`)

Side-by-side testing confirmed `v1-androidfixed` ran cleanly on Android but produced noticeably shallower ripples than desktop `v12` due to the leftover workarounds from the earlier debugging step:

- **Restored the Sharp 4-Neighbor Axial Wave Stencil:** Reverted the diffusive 9-point diagonal stencil back to pure `0.25` axial weights in `updateMat` (`1/185 s` fixed step).
- **Removed Input & Swimmer Throttles:** Dropped the `35 ms` `pointermove` and `0.08 s` swimmer splash throttles and restored full drop radii and strengths (`0.055 / 0.12` on click, up to `0.045 / 0.085` on pointer drag, and `0.048 / 0.03 + speedY * 1.8` on swimmer breach), while retaining all four Android WebGL fixes (`highp sampler2D`, `UnsignedByteType` caustics, smooth `normalMat`, `MANUAL_WATER_FILTER`, trig-free `skyHash`) and `0.85×` / `0.65×` `refractionScale`.

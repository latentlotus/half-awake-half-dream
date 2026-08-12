---
name: half-awake-half-dream
description: "Transform a user-supplied real-world scene photo into a continuous half-awake, half-dream image: preserve the place, geometry, and key subjects while allowing selected regions of the same scene to gradually lose photographic certainty and become watercolor, ink, haze, and unfinished hand-painted structure. Use for cityscapes, riversides, architecture, paths, foliage, skylines, travel photos, and environmental scenes when the user wants reality to dissolve into painting without frames, collage, poster layouts, or a hard split."
---

# Half Awake, Half Dream

Create one continuous world that exists between photography and painting.

The signature result is not a photograph decorated by art. It is the original scene itself changing state: some parts remain materially convincing and awake, while other parts become less certain, more painterly, and more memory-like.

## The Model

Represent the image conceptually with a **wakefulness value**:

`W(p) ∈ [0, 1]`

for each visible region `p`.

- `W ≈ 1`: fully awake — photographic detail, strong material cues, precise edges.
- `W ≈ 0`: deeply dreaming — simplified paint, broken contours, haze, pigment, omission.
- intermediate values: the transition itself.

Do not show this notation to the user unless it helps explain the method.

The goal is not a 50/50 split. The goal is a spatially coherent **wakefulness landscape** whose values vary smoothly according to depth, attention, light, atmosphere, and object importance.

## Six-Stage Workflow

Use this workflow in order.

### 1. Lock

Choose the smallest set of scene elements that must not drift.

These are **fidelity locks**. They usually include two to five of:

- a distinctive sign or object;
- a bridge silhouette;
- a path or shoreline direction;
- a facade with a unique shape;
- a tower cluster;
- a stone wall;
- a tree mass or hanging branch pattern;
- a horizon or strong overlap relationship.

For each lock, preserve:

- identity;
- position;
- scale;
- orientation;
- important overlaps;
- the perspective needed to recognize the original place.

Do not preserve every small detail. Preserve what makes this particular scene this particular scene.

### 2. Map

Assign a rough wakefulness pattern across the image.

Prefer a continuous map instead of binary regions.

Useful drivers:

- foreground vs. distance;
- visual importance;
- atmospheric haze;
- reflected light;
- material hardness;
- foliage density;
- repetition;
- occlusion;
- local contrast;
- quiet empty space.

Typical default:

- strongest locks: `W ≈ 0.75–1.0`;
- nearby support areas: `W ≈ 0.55–0.8`;
- transition regions: `W ≈ 0.3–0.6`;
- distant or atmospheric regions: `W ≈ 0.05–0.35`.

These are design guides, not strict numeric requirements.

### 3. Flow

Decide how the dream state propagates through the scene.

Use a **dream flow** that follows something already present in the image rather than an arbitrary left/right mask.

Good flow sources include:

- increasing depth;
- mist or fog;
- a river or shoreline;
- a road or walkway;
- hanging willow branches;
- tree canopy direction;
- architectural recession;
- shadow falloff;
- a gradient from dense detail to open sky;
- repeated windows or railings disappearing into distance.

A strong flow lets one object cross several wakefulness levels without becoming a different object.

### 4. Dissolve

Translate changes in wakefulness into visible changes.

Use a small set of **dissolution operators** rather than applying one global style filter.

Core operators:

- **Texture Fade** — reduce photographic surface information while preserving large form.
- **Contour Evaporation** — let complete edges become partial, broken, or implied.
- **Detail Compression** — merge repeated windows, leaves, stones, ripples, grass, or railings into larger rhythms.
- **Pigment Diffusion** — replace exact local color with translucent watercolor spread.
- **Atmospheric Thinning** — weaken contrast and specificity with mist, light, or pale wash.
- **Unfinished Continuation** — allow an object to continue as sketch or brush gesture after realistic detail disappears.
- **Material Translation** — let concrete, glass, foliage, water, or stone each become painterly in a way that still suggests its original material.

Use only the operators that suit the scene.

### 5. Render

Write a generation prompt that describes only the visible result.

The prompt must:

- name the source image as the direct edit target;
- state the fidelity locks;
- describe where wakefulness stays high;
- describe how certainty decreases through the scene;
- describe which dissolution operators are used;
- preserve the original geometry and atmosphere;
- forbid visual packaging that is not part of the scene.

Read `references/prompt-builder.md` when a full prompt pattern is useful.

### 6. Diagnose

After generation, identify the main failure mode before revising.

Do not stack more style words blindly.

Read `references/diagnostics.md` for correction rules.

## Continuity Law

The same object may change rendering state, but it must remain the same object.

Across the reality-to-dream transition, preserve when relevant:

- topology;
- projective direction;
- relative scale;
- connection points;
- major silhouette;
- overlap order;
- path continuity;
- bridge span and support logic;
- tree or vine growth direction.

A building may lose windows and texture, but should not become a different building.
A bridge may fade into ink, but should not change its span.
A path may dissolve into mist, but should still lead where the original path leads.

## Clarity Budget

Treat high-fidelity detail as a limited resource.

Spend it on the scene's most important locks.

Do not spend equal detail everywhere.

Examples:

- a red sign can remain vivid while surrounding trees soften;
- a foreground stone parapet can stay tactile while the river becomes wash;
- a distinctive green-glass facade can remain sharp while distant towers become pale contour;
- a nearby willow strand can stay readable while deeper foliage merges into pigment.

This uneven allocation is a feature, not an error.

## Default Visual Language

Use **watercolor-led rendering** unless the user asks for another medium.

Preferred supporting behavior:

- diluted ink for shadow and foliage;
- fine broken linework for architecture;
- translucent color layers;
- selective soft edges;
- restrained paper-light openings;
- misty atmospheric depth;
- incomplete marks in low-wakefulness regions.

Avoid making every region equally painterly.

## Scene Types

For scene-specific guidance, read `references/scene-strategies.md`.

Especially suitable:

- dense urban streets;
- bridges and riversides;
- willow-framed paths;
- green retaining walls;
- skyline and hillside views;
- quiet walkways and alleys;
- architecture under haze;
- travel scenery with one strong visual anchor.

## Hard Constraints

Unless the user explicitly asks for them, do not add:

- a border or external frame;
- a paper window around the photo;
- torn-paper composition;
- scrapbook collage;
- poster layout;
- decorative text;
- stickers, tape, stamps, coordinates, labels, or UI;
- arbitrary color blocks;
- an exact vertical or horizontal style split;
- a uniform watercolor texture over the entire image;
- unrelated fantasy scenery.

Do not reproduce an existing watermark. If the source contains one, omit it when possible.

## Visual Identity Boundary

Keep the visual identity of Half Awake, Half Dream centered on **in-scene state change**.

By default, avoid combinations that make the result read as an externally designed page rather than a changing world:

- a real photograph surviving as a separate rectangular or irregular photo block;
- a central photographic patch surrounded by illustration;
- obvious torn fibers or cut-paper edges separating reality from painting;
- an off-white paper page acting as a background outside the photographed world;
- a photo anchor connected to an external monochrome line-art field;
- a single high-saturation graphic color used as an artificial bridge between photo and illustration;
- large blank paper layouts populated by a few cutout-like figures or objects;
- editorial micro-text, coordinates, issue numbers, captions, or typewriter-style labels;
- tape, pasted paper, print-registration errors, halftone decoration, scrapbook marks, or other page-design devices.

All default visual change should originate **inside the photographed scene**.

Create identity through:

- wakefulness change;
- texture loss;
- contour evaporation;
- detail compression;
- pigment diffusion;
- material translation;
- atmospheric thinning;
- unfinished continuation.

If a region becomes nearly blank, that blankness should arise naturally from an existing source condition such as sky, mist, glare, water haze, distance, or light — not from adding an external page around the scene.

## Default Mode

Use **Balanced Drift** by default:

- preserve two or three strong fidelity locks;
- keep the foreground or focal structure more awake;
- let repeated, distant, atmospheric, or organic detail drift further into dream;
- maintain a broad, soft transition;
- preserve the source composition.

Alternative modes are defined in `references/wakefulness-modes.md`.

## Output Behavior

When an image tool is available and the user asks to generate or edit an image, generate directly unless the user explicitly asks to inspect the prompt first.

When only text output is possible, return the compiled image-generation prompt.

The intended emotional residue is:

> The place is still real, but reality is no longer fully certain.

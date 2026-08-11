# Prompt Builder

Use this file to compile source-specific instructions for an image model.

The central rule is simple:

**Describe a changing certainty state inside one scene. Do not describe a photograph plus a separate artwork.**

## Builder Order

Write prompts in this order:

1. Direct edit target.
2. Fidelity locks.
3. High-wakefulness regions.
4. Dream flow.
5. Dissolution operators.
6. Continuity requirements.
7. Native mood and palette.
8. Explicit exclusions.
9. Source orientation or requested aspect ratio.

## General Template

```text
Edit the supplied image directly.

Preserve the original place, composition, perspective, and spatial relationships. Keep these fidelity locks clearly recognizable: [LOCKS].

Create one continuous scene whose photographic certainty changes across space. Keep [HIGH-W REGIONS] comparatively concrete, materially readable, and detailed.

Let dream flow follow [DEPTH / HAZE / PATH / WATER / FOLIAGE / ARCHITECTURAL RECESSION]. Across [TRANSITION REGIONS], progressively reduce photographic certainty without changing the underlying objects or geometry.

Use these dissolution behaviors: [OPERATORS]. Let [DREAM REGIONS] become more painterly through translucent watercolor, diluted ink, incomplete contour, atmospheric thinning, and selective omission where appropriate.

Keep the same object identity, perspective, scale, overlaps, and major silhouette through the transition. The realistic and painterly states must describe the same world.

Preserve the source's native light, dominant colors, and emotional atmosphere. Keep [SOURCE ACCENT] if it is important to the image.

Do not add an outer frame, torn-paper composition, collage, poster layout, decorative typography, stickers, labels, UI, or arbitrary graphic elements. Do not create a hard 50/50 split. Do not apply one uniform watercolor filter to every pixel.

The result should feel calm, lucid, and memory-like: a real place whose certainty gradually slips into painting.
```

## Operator Phrases

### Texture Fade

```text
Let fine surface texture disappear before large form disappears.
```

### Contour Evaporation

```text
Allow complete edges to become interrupted, faint, or implied as wakefulness decreases.
```

### Detail Compression

```text
Merge repeated micro-detail into grouped visual rhythms instead of preserving every individual element.
```

### Pigment Diffusion

```text
Let local color spread into translucent watercolor blooms while preserving the object's large-scale color identity.
```

### Atmospheric Thinning

```text
Reduce contrast and specificity through light, haze, and pale wash rather than simple Gaussian blur.
```

### Unfinished Continuation

```text
Let realistic structure continue as sparse sketch lines or brush gestures after photographic detail fades.
```

### Material Translation

```text
Preserve the material impression while changing representation: glass stays luminous and reflective, stone stays heavy, water stays fluid, foliage stays directional, concrete stays structural.
```

## Short Prompt Variant

Use when the image model benefits from brevity.

```text
Edit this source image directly. Preserve the original place, perspective, and key anchors: [LOCKS]. Keep [HIGH-W REGIONS] more photographic. Let certainty decrease naturally through [FLOW], so [DREAM REGIONS] dissolve into watercolor, diluted ink, incomplete contour, and atmosphere while remaining the same objects in the same geometry. Compress repeated detail rather than drawing everything. No frame, torn paper, collage, poster layout, hard split, or global watercolor filter. Keep the source mood and palette. Make the place feel half awake and half remembered.
```

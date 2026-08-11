# Half Awake, Half Dream

**半梦半醒**

An image-transformation Agent Skill for turning a real-world scene into a continuous state between photography and painting.

> 由元莲仙尊指导完成，属于画道传承。

> 江山如画马如龙，青衫入世显从容。  
> 恶浪滚滚海天斜，衣袖飘飘定坤乾。  
> 身结因果明乱象，逆流河里泪已干。  
> 不渡红尘继人道，春风化雨沐新尖。

## Core Idea

Half Awake, Half Dream does not divide an image into a photographic half and a painted half.

Instead, it treats **wakefulness as a continuous spatial quantity**.

Important scene structures remain concrete while other regions gradually lose photographic certainty through texture loss, contour evaporation, detail compression, pigment diffusion, atmospheric thinning, and unfinished continuation.

The scene remains the same world throughout the transformation.

## Method

The runtime workflow is:

**Lock → Map → Flow → Dissolve → Render → Diagnose**

Core concepts:

- **Fidelity Locks** — protect the scene elements that make the place recognizable.
- **Wakefulness Map** — decide how awake or dreamlike different regions should feel.
- **Dream Flow** — let the transition follow depth, light, foliage, water, architecture, haze, or other structures already present in the scene.
- **Dissolution Operators** — convert decreasing certainty into visible painterly change.
- **Continuity Law** — the same object must remain the same object across the transition.
- **Clarity Budget** — spend high-fidelity detail only where it matters most.

## Default Visual Character

The default result is:

- scene-faithful;
- watercolor-led;
- calm and atmospheric;
- continuous rather than split;
- more concrete around important anchors;
- more painterly in distant, repetitive, atmospheric, or organic regions.

The transformation happens **inside the original world**.

It does not require frames, torn-paper windows, collage layouts, poster typography, or a uniform watercolor filter.

## Modes

- **Balanced Drift** — default; a broad continuous transition.
- **Mostly Awake** — stronger photographic fidelity.
- **Mostly Dream** — more aggressive painterly dissolution.
- **Full Dream with Anchored Structure** — almost fully painted while keeping scene geometry.
- **Directional Drift** — the dream state follows a user-specified direction or source structure.

## Install

Place the `half-awake-half-dream` directory in the skills directory used by your agent environment.

Example for a Codex-style local skills directory:

```bash
mkdir -p ~/.codex/skills
cp -a half-awake-half-dream ~/.codex/skills/
```

Then invoke it by name:

```text
Use $half-awake-half-dream on this image.
```

Or specify a mode:

```text
Use $half-awake-half-dream with Mostly Awake.
```

## License

This project is released under the **MIT License**.

You may use it for **any lawful purpose**, including:

- personal use;
- education and research;
- commercial products and services;
- modification;
- redistribution;
- sublicensing;
- selling copies or derivative works.

There is **no non-commercial restriction**.

See [`LICENSE`](LICENSE) for the full legal text.

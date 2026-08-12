# Half Awake, Half Dream

![Half Awake, Half Dream Example](examples/results/scene_05_dream.png)

**半梦半醒**

A scene-preserving image transformation skill that lets a real photograph drift continuously into watercolor, ink, sketch, haze, and dream.

> 由元莲仙尊指导完成，属于画道传承。

> 江山如画马如龙，青衫入世显从容。  
> 恶浪滚滚海天斜，衣袖飘飘定坤乾。  
> 身结因果明乱象，逆流河里泪已干。  
> 不渡红尘继人道，春风化雨沐新尖。

---

## What is Half Awake, Half Dream?

Half Awake, Half Dream is designed for transforming **real-world scene photographs** into images that feel suspended between photography and painting.

The goal is not to place a photograph inside a decorative painting, and not to apply one global watercolor filter.

Instead, the **same scene remains continuous** while different parts gradually lose photographic certainty:

- concrete texture becomes lighter;
- repeated detail becomes compressed;
- contours begin to evaporate;
- foliage dissolves into pigment;
- distant architecture fades into sketch and wash;
- water, sky, haze, and light become increasingly dreamlike.

The place should still feel like the same place.

The scene is not replaced. It simply becomes less certain.

---

## Core Idea

Half Awake, Half Dream treats visual reality as a continuous field rather than a binary split.

Conceptually, every region of the image has a degree of wakefulness:

- **more awake** → photographic, concrete, detailed;
- **in transition** → partially simplified, softer, less certain;
- **more dreamlike** → painterly, translucent, unfinished, atmospheric.

The default workflow is:

**Lock → Map → Flow → Dissolve → Render → Diagnose**

### Fidelity Locks

Protect the elements that make the source image recognizable.

Examples:

- a distinctive sign;
- a bridge;
- a building facade;
- a riverside path;
- a stone wall;
- a skyline silhouette;
- an important foreground tree.

### Wakefulness Map

Decide which regions should remain more real and which may become more dreamlike.

### Dream Flow

Let the transition follow structures that already exist in the photograph:

- depth;
- distance;
- haze;
- lighting;
- water;
- foliage density;
- architectural repetition;
- occlusion;
- perspective.

### Dissolution

Translate decreasing visual certainty into painterly behavior:

- texture loss;
- contour evaporation;
- detail compression;
- pigment diffusion;
- atmospheric thinning;
- material translation;
- unfinished continuation.

### Continuity

The real and painted states must still describe the **same objects, same geometry, same perspective, and same world**.

## Examples

Real-world transformation examples are available here:

[Example Gallery](examples/README.md)

The gallery includes original photographs and their Half Awake, Half Dream transformations.

---

# Quick Start

## 1. Install the skill

### Codex: where local skills belong

For current Codex versions, user-level local skills are discovered from:

```text
$HOME/.agents/skills
```

Repository-scoped skills are discovered from:

```text
<repository>/.agents/skills
```

Codex scans repository-level `.agents/skills` directories from the current working directory up to the repository root.

> **Important:** Older examples on the internet may use `~/.codex/skills`. For current Codex local skill discovery, use `$HOME/.agents/skills` for user-level skills.

The skill folder itself should look like this:

```text
.../.agents/skills/
└── half-awake-half-dream/
    ├── SKILL.md
    ├── references/
    ├── agents/
    └── ...
```

`SKILL.md` must be directly inside the `half-awake-half-dream` folder.

---

### Linux

Install directly from GitHub:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/latentlotus/half-awake-half-dream.git \
  ~/.agents/skills/half-awake-half-dream
```

If you already cloned the repository somewhere else:

```bash
mkdir -p ~/.agents/skills
cp -a half-awake-half-dream ~/.agents/skills/
```

Verify:

```bash
test -f ~/.agents/skills/half-awake-half-dream/SKILL.md && echo "Skill installed"
```

---

### macOS

Codex uses the same user-scope location:

```text
~/.agents/skills
```

Install with Terminal:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/latentlotus/half-awake-half-dream.git \
  ~/.agents/skills/half-awake-half-dream
```

If the repository is already on your Mac:

```bash
mkdir -p ~/.agents/skills
cp -a half-awake-half-dream ~/.agents/skills/
```

Verify:

```bash
test -f ~/.agents/skills/half-awake-half-dream/SKILL.md && echo "Skill installed"
```

---

### Windows — native Codex / PowerShell

The ChatGPT desktop app on Windows can run Codex natively using PowerShell.

For a normal Windows user profile, Codex's user-level skill path corresponds to:

```text
C:\Users\<your-username>\.agents\skills
```

In PowerShell, install with:

```powershell
$skillsDir = Join-Path $HOME ".agents\skills"
New-Item -ItemType Directory -Force -Path $skillsDir | Out-Null

git clone `
  https://github.com/latentlotus/half-awake-half-dream.git `
  (Join-Path $skillsDir "half-awake-half-dream")
```

Verify:

```powershell
Test-Path (Join-Path $HOME ".agents\skills\half-awake-half-dream\SKILL.md")
```

If the command returns:

```text
True
```

the files are in the expected location.

If `git` is not installed on Windows, install Git first:

```powershell
winget install Git.Git
```

Then open a new terminal and repeat the clone command.

---

### Windows — Codex running inside WSL2

The Windows desktop app can run the Codex agent either natively on Windows or inside WSL2.

If **the Codex agent itself is configured to run in WSL2**, install the skill inside the Linux home directory of that WSL distribution:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/latentlotus/half-awake-half-dream.git \
  ~/.agents/skills/half-awake-half-dream
```

Verify from the WSL shell:

```bash
test -f ~/.agents/skills/half-awake-half-dream/SKILL.md && echo "Skill installed"
```

A typical location will therefore be similar to:

```text
/home/<linux-user>/.agents/skills/half-awake-half-dream
```

Do not confuse this with the native Windows location:

```text
C:\Users\<windows-user>\.agents\skills\half-awake-half-dream
```

Use the skill directory that belongs to the environment in which the Codex agent is actually running.

In the Windows desktop app, the agent is Windows-native by default. If you switch the agent to WSL, restart the app before testing the skill.

---

### Repository-scoped installation

If you want the skill to be available only while Codex is working in one repository, install it into that repository's `.agents/skills` directory instead of your user home.

From the repository root:

```bash
mkdir -p .agents/skills
git clone https://github.com/latentlotus/half-awake-half-dream.git \
  .agents/skills/half-awake-half-dream
```

Equivalent structure:

```text
your-project/
├── .agents/
│   └── skills/
│       └── half-awake-half-dream/
│           └── SKILL.md
└── ...
```

This is useful when a team wants the skill version to travel with a specific repository.

---

### Updating an existing Git installation

If you installed the skill with `git clone`, update it with:

#### Linux / macOS / WSL

```bash
cd ~/.agents/skills/half-awake-half-dream
git pull
```

#### Windows PowerShell

```powershell
Set-Location (Join-Path $HOME ".agents\skills\half-awake-half-dream")
git pull
```

---

### Confirm that Codex can see the skill

Codex normally detects local skill changes automatically. If a newly installed or updated skill does not appear, restart Codex.

In **Codex CLI or the Codex IDE extension**:

```text
/skills
```

opens the skills selector.

You can also type:

```text
$
```

and select:

```text
half-awake-half-dream
```

For direct invocation:

```text
$half-awake-half-dream
```

Then continue with your image request.

Example:

```text
$half-awake-half-dream

Transform the attached photograph using Balanced Drift.
Preserve the original scene geometry and let the distant background dissolve into watercolor.
```

---

### ChatGPT Skills

If your ChatGPT account or workspace exposes the Skills feature, you can install the skill through the Skills UI rather than copying it into a local Codex directory.

In ChatGPT:

1. Open **Plugins**.
2. Open the **Skills** tab.
3. Choose **Create**.
4. Choose **Upload from your computer**.
5. Upload the skill package/folder as supported by the interface.

To explicitly select an installed skill in ChatGPT, use:

```text
@
```

and choose **Half Awake, Half Dream**.

ChatGPT and local Codex installations are separate surfaces; do not assume that installing a personal skill in one surface automatically installs it everywhere.

---

### Other Agent hosts

This repository uses a standard `SKILL.md`-based skill structure.

For other agents that support Agent Skills, follow that agent's own installation path and invocation syntax.

Do not assume that Codex's `$HOME/.agents/skills` path or `$skill-name` invocation syntax applies to every third-party agent.

---

## 2. Give the agent an image

Attach or provide the source photograph normally.

Half Awake, Half Dream works best with:

- city streets;
- architecture;
- bridges;
- riversides;
- paths and alleys;
- mountains and skylines;
- trees and dense foliage;
- quiet travel photographs;
- scenes with strong depth or atmosphere.

---

## 3. Ask the agent to use the skill

The exact syntax depends on the agent host.

### Recommended explicit form

If your agent supports named skills, use:

```text
Use $half-awake-half-dream on this image.
```

Then add your request:

```text
Use $half-awake-half-dream on this image.

Keep the foreground building relatively awake.
Let the distant skyline gradually dissolve into watercolor and faint architectural linework.
Preserve the original perspective and composition.
```

### Natural-language form

If the agent does not expose a special skill command, simply say:

```text
Use the half-awake-half-dream skill to process this image.

Keep the original scene recognizable.
Let the distant parts become more dreamlike while the foreground remains clearer.
```

### Codex invocation syntax

For Codex CLI and the Codex IDE extension, the supported discovery/invocation flow is:

```text
/skills
```

to browse installed skills, or type:

```text
$
```

to mention a skill directly.

For this skill, explicit invocation is:

```text
$half-awake-half-dream
```

Do **not** assume `/half-awake-half-dream` is a valid command. `/skills` is the Codex skill selector; `$half-awake-half-dream` is the explicit skill mention.

---

# The Easiest Way to Use It

For most images, you do not need to write a long prompt.

A good minimal request is:

```text
Use $half-awake-half-dream on this image.

Preserve the original scene and use the default Balanced Drift mode.
```

The skill will determine:

- which objects should remain visually grounded;
- where the dream transition should begin;
- which details can be compressed;
- how watercolor, ink, line, haze, and unfinished marks should appear;
- how to preserve the scene's original geometry.

---

# Modes

## Balanced Drift

**Recommended default.**

```text
Use $half-awake-half-dream with Balanced Drift.
```

Best when you want:

- a strong sense of the original place;
- visible but natural painterly transformation;
- no hard separation between photo and painting;
- a balanced “half awake, half dream” feeling.

Example:

```text
Use $half-awake-half-dream with Balanced Drift.

Keep the bridge and foreground path recognizable.
Let the river, distant bridge detail, haze, and willow canopy gradually become watercolor.
```

## Mostly Awake

Use when you want stronger photographic fidelity.

```text
Use $half-awake-half-dream with Mostly Awake.
```

Best for:

- architecture;
- landmarks;
- signs;
- street photography;
- scenes where identity matters more than stylization.

Example:

```text
Use $half-awake-half-dream with Mostly Awake.

Keep the main building and sign highly faithful.
Only let the sky, distant towers, and foliage soften into watercolor and ink.
```

## Mostly Dream

Use when you want a stronger illustrated feeling.

```text
Use $half-awake-half-dream with Mostly Dream.
```

Best for:

- foliage;
- mist;
- rivers;
- mountains;
- quiet paths;
- atmospheric landscapes.

Example:

```text
Use $half-awake-half-dream with Mostly Dream.

Preserve the walkway and stone wall as recognizable anchors.
Let most of the vegetation and background dissolve into loose green watercolor and mist.
```

## Full Dream with Anchored Structure

Use when you want the whole image to become painterly while keeping the original scene geometry.

```text
Use $half-awake-half-dream with Full Dream with Anchored Structure.
```

Example:

```text
Use $half-awake-half-dream with Full Dream with Anchored Structure.

Turn the full scene into a watercolor-and-ink painting,
but preserve the building layout, bridge shape, perspective, and skyline.
```

## Directional Drift

Use when you want the dream state to travel in a particular direction.

Examples:

```text
Use $half-awake-half-dream with Directional Drift.

Let the scene become progressively more dreamlike from foreground to background.
```

```text
Let the dream transition follow the river toward the horizon.
```

```text
Keep the center awake and let the image dissolve outward through the foliage and sky.
```

Directional Drift does **not** mean making a hard left/right split.

---

# How to Write Better Requests

You usually only need to describe three things.

## 1. What must remain recognizable?

Examples:

```text
Keep the red sign clearly readable.
```

```text
Preserve the bridge geometry.
```

```text
Keep the nearest stone wall realistic.
```

```text
Do not change the building arrangement.
```

## 2. Where should the image become more dreamlike?

Examples:

```text
Let the distant buildings become increasingly painterly.
```

```text
Let the willow canopy dissolve into green watercolor.
```

```text
Make the river and far shore softer and more dreamlike.
```

```text
Let the sky become almost unfinished watercolor.
```

## 3. What painting language do you prefer?

The default is watercolor-led.

You may ask for:

```text
watercolor
```

```text
watercolor + light ink
```

```text
watercolor + architectural sketch lines
```

```text
soft ink wash
```

```text
pencil contour + pale watercolor
```

One main language plus one supporting language usually gives the most coherent result.

---

# Recommended Prompt Patterns

## City Scene

```text
Use $half-awake-half-dream with Balanced Drift.

Preserve the foreground architecture and the main sign.
Let repeated windows and distant towers progressively lose detail,
becoming pale architectural linework and blue-gray watercolor.
Keep the original perspective and skyline.
```

## Riverside Scene

```text
Use $half-awake-half-dream with Balanced Drift.

Keep the nearest walkway, stone wall, and bridge geometry grounded.
Let the river, distant bridge, far shore, and haze gradually dissolve into soft blue-gray watercolor.
Let hanging willow branches transition from readable leaves into translucent brush lines.
```

## Green Wall / Dense Foliage

```text
Use $half-awake-half-dream with Mostly Dream.

Keep the stone wall, nearby grass, and path readable.
Compress the dense leaves into flowing green pigment masses.
Preserve the original direction of the vines and branches.
Let the distance dissolve into light and mist.
```

## Skyline

```text
Use $half-awake-half-dream with Balanced Drift.

Preserve the skyline silhouette and the arrangement of the towers.
Keep one foreground element comparatively concrete.
Let repeated windows compress into rhythmic marks,
and let the distant buildings fade into pale watercolor haze.
```

---

# What You Usually Should NOT Ask For

Half Awake, Half Dream is designed around **in-scene transformation**.

Unless you intentionally want a different result, avoid asking for:

- a photo inside a painted frame;
- torn-paper windows;
- scrapbook layouts;
- poster typography;
- stickers or tape;
- magazine-style captions;
- a clean 50/50 split;
- a hard vertical dividing line;
- one global watercolor filter;
- unrelated fantasy architecture;
- completely redesigned scenery.

The skill works best when the original world remains spatially continuous.

---

# If the Result Looks Wrong

## The whole image became a watercolor filter

Try:

```text
Keep the main foreground subject clearly photographic.
Only let the distant and atmospheric regions become strongly painterly.
```

## The image became two separate halves

Try:

```text
Do not use a hard split.
Let the transition follow depth, foliage, haze, water, and object boundaries.
Allow individual objects to gradually change state.
```

## The original scene changed too much

Try:

```text
Increase fidelity.
Preserve the original geometry, object placement, perspective, and skyline.
Only simplify surface texture and repeated detail.
```

Or use:

```text
Mostly Awake
```

## The result is not dreamlike enough

Try:

```text
Increase dream intensity in the background.
Use stronger contour evaporation, pigment diffusion, and atmospheric thinning.
Keep only the most important foreground anchors highly concrete.
```

Or use:

```text
Mostly Dream
```

## The foliage is too detailed

Try:

```text
Do not render every leaf.
Merge repeated leaves into larger pigment masses while preserving branch direction and canopy silhouette.
```

## Architecture looks traced rather than painted

Try:

```text
Compress repeated windows and facade detail into structural rhythm.
Use broken architectural contours and pale wash rather than tracing every feature.
```

---

# A Note About Image Models

Half Awake, Half Dream is a **control method**, not an image model.

Results depend on the capabilities of the image-generation or image-editing model used by your agent.

Strong instruction-following image editors can often produce the effect directly from the compiled prompt.

Weaker or local models may:

- turn the whole image into one style;
- lose important scene details;
- fail to maintain the same object across the transition;
- require masks, depth control, edge control, or regional image-to-image workflows.

The skill is intended to provide the visual logic even when the backend changes.

---

# Examples

Example images are included in this repository.

The example source photographs are **real photographs**, not synthetic source scenes.

Special thanks to my friend **@justlove** for providing the real-world photography used in the examples.

When example transformations are shown, the repository should clearly distinguish:

- the original photograph;
- the transformed result;
- the mode used;
- any important user instructions.

Suggested structure:

```text
examples/
├── city/
│   ├── original.jpg
│   └── result.jpg
├── riverside/
│   ├── original.jpg
│   └── result.jpg
└── greenery/
    ├── original.jpg
    └── result.jpg
```

---

# Repository Structure

```text
half-awake-half-dream/
├── SKILL.md
├── README.md
├── LICENSE
├── VERSION
├── MANIFEST.json
├── agents/
│   └── openai.yaml
├── examples/
│   ├── README.md
│   ├── original/
│   └── results/
└── references/
    ├── diagnostics.md
    ├── dissolution-operators.md
    ├── prompt-builder.md
    ├── scene-strategies.md
    └── wakefulness-modes.md
```

### `SKILL.md`

Main behavior and decision logic.

### `references/dissolution-operators.md`

Detailed methods for turning decreasing visual certainty into painterly change.

### `references/wakefulness-modes.md`

Definitions of the available wake/dream modes.

### `references/scene-strategies.md`

Guidance for common scene types such as architecture, riversides, foliage, paths, and skylines.

### `references/prompt-builder.md`

Rules for compiling scene analysis into an image-generation instruction.

### `references/diagnostics.md`

Failure modes and recommended corrections.

---

# License

Half Awake, Half Dream is released under the **MIT License**.

You may use it for any lawful purpose, including:

- personal use;
- education;
- research;
- commercial products;
- commercial services;
- modification;
- redistribution;
- sublicensing;
- selling copies;
- building derivative tools and workflows.

There is **no non-commercial restriction**.

See [`LICENSE`](LICENSE) for the full license text.

---

---

# Codex Documentation References

The installation and invocation instructions above follow the current OpenAI Codex documentation:

- [Build skills — OpenAI / Codex](https://learn.chatgpt.com/docs/build-skills)
- [ChatGPT desktop app for Windows — OpenAI](https://learn.chatgpt.com/docs/windows/windows-app)
- [Codex with WSL — OpenAI](https://learn.chatgpt.com/docs/windows/wsl)
- [Skills in ChatGPT — OpenAI Help Center](https://help.openai.com/en/articles/20001066)


# Version

Current public release:

```text
1.0.0
```

---

## One-line philosophy

**Keep the world. Change its certainty.**

**留其世界，化其清醒。**

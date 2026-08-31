# Japanese Travel & Pink-Haze Forest Photo Grading Skill

English · [简体中文](README.md)

![Japanese travel and pink-haze forest photo grading brand banner](assets/brand/photo-grading-hero.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-CFAFB8.svg)](LICENSE)
[![Codex Skill](https://img.shields.io/badge/Codex-Skill-294A3A.svg)](SKILL.md)
[![Privacy reviewed](https://img.shields.io/badge/public_examples-privacy_reviewed-657A69.svg)](SECURITY.md)

A Codex skill for photography color grading. It reads the source image first, then selects an appropriate direction: airy Japanese travel, soft-pink travel, light Showa nostalgia, stronger Showa retro film, restrained green forest, or pink-haze backlit forest.

The skill focuses on color, exposure, contrast, and lighting atmosphere. It does not intentionally change identity, architecture, composition, or scene content.

## Available styles

| Style | What it feels like | Best for |
| --- | --- | --- |
| Japanese Airy Travel | A clean, bright travel album with natural color and soft shadows | Architecture, streets, coastlines, cafés, daytime portraits |
| Japanese Soft-Pink Travel | Real travel photography with a subtle blush-pink morning glow | European architecture, stone, brick, sunsets, pale skies |
| Japanese Showa Light | A cheerful old magazine or family album: nostalgic but not dirty | Campuses, parks, beaches, vintage outfits, sunny streets |
| Japanese Showa Retro Film | More obvious aged color negative character, with fade and fine grain | Stations, old streets, signs at night, tungsten interiors |
| Restrained Green Forest | Green leads the palette while skin stays healthy and separate | Forests, parks, ferns, portraits against dark foliage |
| Pink-Haze Backlit Forest | Rosy skin, deep forest greens, veil highlights, and believable rim light | Forest portraits, floral dresses, veils, backlit hair |

Detailed color relationships, suitable scenes, common failure modes, and reusable prompts are documented in [Style Recipes](references/style-recipes-en.md).

## Public examples

All public PNGs were pixel-only re-encoded. They contain no EXIF, GPS, camera/device details, capture time, XMP, or image-generation provenance metadata.

### Everyday travel photography: Japanese Soft-Pink Travel

The top or left side is the source; the bottom or right side is the graded result.

![Japanese soft-pink travel example 1](examples/public/travel-soft-pink-before-after-01.png)

![Japanese soft-pink travel example 2](examples/public/travel-soft-pink-before-after-02.png)

### Forest portrait photography: green-led palette

To protect privacy, the identities in these forest examples were replaced with AI-generated identities. The images demonstrate color, luminosity, skin/green separation, and haze only; they are not references for a real person's appearance.

![Restrained green forest example 1](examples/public/forest-green-before-after-01.png)

![Restrained green forest example 2](examples/public/forest-green-before-after-02.png)

For the source condition, selected direction, grading decisions, and locked content behind every image, read the [four complete case studies](examples/README.en.md).

## Usage

Attach a photo you are authorized to edit and name the desired style:

```text
$photo-pink-haze-forest Grade this architecture photo as Japanese Soft-Pink Travel at medium strength. Preserve the sky and architectural detail.
```

```text
$photo-pink-haze-forest Match this forest portrait set to Restrained Green Forest. Let green lead, but do not let skin turn cyan or green.
```

```text
$photo-pink-haze-forest Use Japanese Showa Retro Film with fine grain, no fake light leaks, and no scene changes.
```

You can also ask the skill to recommend a direction:

```text
$photo-pink-haze-forest Decide whether this photo suits Japanese Airy, Showa Light, or Soft-Pink Travel, and explain the differences before editing.
```

Helpful details to include:

- Desired style name.
- Light, medium, or strong intensity.
- Content that must remain unchanged.
- Your priority: skin tone, sky, greens, rim light, haze, or grain.
- Whether this is a single test edit or a full batch match.

## Working principles

- Every edit starts from the source image; revisions do not stack repeatedly on an old export.
- Color grading is not repainting: no face swap, feature changes, architectural changes, fake sun, or invented flare.
- Batches are matched by visual results rather than identical slider values.
- The default remains photographic and believable, avoiding global pink casts, neon green, creamy-yellow veils, and excessive haze.
- Source files are preserved. Public examples require explicit authorization and privacy review.

## Installation

### Option 1: Download a ZIP (no Git required)

1. Open the [latest release](https://github.com/TrinityYao54/photo-pink-haze-forest-skill/releases/latest).
2. Under `Assets`, download `Source code (zip)` and extract it.
3. Rename the extracted folder to `photo-pink-haze-forest`.
4. Move the whole folder into the Codex Skills directory:
   - macOS / Linux: `~/.codex/skills/`
   - Windows: `%USERPROFILE%\.codex\skills\`
5. If the skill does not appear immediately, quit and restart Codex.

After installation, `~/.codex/skills/photo-pink-haze-forest/SKILL.md` should exist.

### Option 2: Use Git

```bash
git clone https://github.com/TrinityYao54/photo-pink-haze-forest-skill.git ~/.codex/skills/photo-pink-haze-forest
```

To update an existing Git installation:

```bash
cd ~/.codex/skills/photo-pink-haze-forest
git pull
```

### Uninstall

Quit Codex, delete the `photo-pink-haze-forest` folder from `.codex/skills/`, and restart Codex. Removing the skill does not delete source photographs or exported edits.

## Privacy

Only explicitly approved and metadata-sanitized public examples belong in this repository. Originals, private style references, HEIC/RAW files, working copies, local paths, and unauthorized portraits must not be committed.

The public forest examples use AI identity replacement for privacy. This does not authorize identity replacement in normal grading tasks: the skill locks the identity and content of each user's source image.

## License

The Skill instructions, configuration, and written documentation are available under the [MIT License](LICENSE).

The example images in `examples/public/` are excluded from the MIT grant and remain all rights reserved. They may be viewed through this repository to understand the intended grading relationships. See the [public example image notice](examples/public/LICENSE.md). The MIT grant does not grant additional rights in any depicted likeness, third-party mark, architecture, or other third-party material.

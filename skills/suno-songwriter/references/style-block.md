# Style Block, Adaptation Rules & Iteration

Load this when building the Style output, assigning energy/structure tags, or troubleshooting weak Suno results.

## Character limits (Suno)

| Field | Hard max | Recommended |
| --- | --- | --- |
| **Style** | 1000 characters | Under **950** |
| **Lyrics** (enriched text including tags) | 5000 characters | Under **3000** |

If lyrics run long, trim tags and ad-libs before cutting the user's lyric words.

Do **not** use the em dash character (`—`) in Style, titles, or lyrics. Use commas, periods, colons, or hyphens (`-`) instead.

## Role split

- **Style:** whole-song sound identity + how the arrangement changes over time.
- **Lyrics brackets:** local section cues (`[Verse]`, `[Chorus]`, performance notes).
- **Exclude Styles:** optional separate field. **Omit by default.** Only add when the user asks, or to fix a recurring unwanted sound after a failed generation. Never bake Exclude into the default Style template.

Style arc and lyric `[section]` tags should reinforce each other (same energy story in both places, lightly).

## Mode picker (default: hybrid)

| Mode | When to use |
| --- | --- |
| **hybrid** (default) | Most requests. Short identity line + arrangement arc. |
| **narrative** | User wants a prose musical story (scene, movement, shift). |
| **timeline** | Clear section-by-section energy map. |
| **structured** | User gave a bullet list of genre / vocals / instruments / BPM. |
| **keywords** | User wants a minimal comma-separated Style. |

Prefer change verbs (`builds`, `strips back`, `opens wide`, `locks in`) over static adjective piles. Put genre names in Style only, never in sung lyrics. Aim under **950** characters.

---

## Mode: hybrid (default)

Identity + arc. No Exclude line.

```
{PRIMARY GENRE / SUBGENRE}, {VOCAL IDENTITY}, {TEMPO FEEL}.
{Scene / starting texture}; {how verses sit}; {how chorus changes}; {bridge or final lift}; {outro}.
```

**Example:**
```
Indie dream-pop, emotional female vocal, ~95 BPM.
Starts intimate and dry with soft guitar and pads under the verse; pre-chorus tightens; chorus opens with light harmonies and gentle reverb; outro fades on pads.
```

---

## Mode: narrative

**Scene + Movement + Shift** in plain prose. Use verbs of change.

```
{Scene: room / vocal proximity / core instruments}.
{Movement: how energy and arrangement grow or recede}.
{Shift: contrast point (bridge strip-back, final lift, fade)}.
```

**Example:**
```
Close dry female vocal over soft piano and muted guitar in a quiet room. Verse stays sparse; drums enter late and stay restrained. Pre-chorus tightens; chorus opens wide with stacked harmonies. Bridge strips to voice and keys; final chorus lifts then fades.
```

---

## Mode: timeline

Explicit section map inside Style (still under 950 chars).

```
Intro: ...
Verse: ...
Pre-chorus: ...
Chorus: ...
Bridge: ...
Final chorus / Outro: ...
```

**Example:**
```
Indie pop, female vocal, ~95 BPM.
Intro: soft pads. Verse: close vocal, light guitar. Pre-chorus: builds. Chorus: fuller drums, light harmonies. Bridge: sparse. Final chorus: slight lift. Outro: pad fade.
```

---

## Mode: structured

Labeled fields only. **No Exclude line.**

```
Genre: "{USER_GENRE_1}, {USER_GENRE_2}"
Instruments: "{USER_VOCAL_PREFERENCE}; {PRIMARY_INSTRUMENTS}; {RHYTHM_ELEMENTS}"
Tags: "{USER_BPM} BPM; {USER_MOOD}; {VOCAL_CHARACTER}; {ERA_STYLE}; {ATMOSPHERE}"
```

Prefer 1-2 genres + 1 mood + optional instruments.

---

## Mode: keywords

Minimal comma list:

```
indie pop, female vocals, 95 BPM, melancholic, soft acoustic, light reverb
```

---

## Exclude (opt-in only)

Do **not** include Exclude in normal Style output.

When warranted, add a **separate** paste-ready block. Put the label `Exclude Styles:` **outside** the fence. Inside the fence: exclusions only (no heading).

Exclude Styles:
```
autotune, trap hi-hats, heavy metal
```

Only if the user requested exclusions, or a prior generation repeatedly drifted into a specific unwanted sound.

---

## Flexible adaptation rules

### Rule 1: Match energy to lyrics

- Soft / intimate -> `[Whispered Verse]`, `[Intimate Vocal Proximity]`
- Powerful / anthemic -> `[Shouted Chorus]`, `[Energy: High]`
- Emotional / vulnerable -> `[Melancholic]`, `[Emotional]`

### Rule 2: Section hints from line shape

Use as **hints for tags/structure only**. Do not rewrite user lines to fit syllable counts.
- Short, punchy lines (about 4-6 syllables) -> likely chorus/hook
- Longer narrative lines -> likely verses
- Repetitive phrases -> chorus

### Rule 3: Dynamic progression (Style + lyrics)

Keep the same arc in Style prose and in lyric section tags:
- Verse 1 -> low to medium
- Pre-Chorus -> medium with build
- Chorus -> high
- Verse 2 -> match or slightly above Verse 1
- Bridge -> contrasting
- Final Chorus -> maximum, often with layered vocals

### Rule 4: Minimal intervention

**Clear, structured lyrics:** essential section labels + 2-3 tags per section.

**Raw, unstructured lyrics:** divide into sections intelligently; still max 2-3 tags per section; add production notes for clarity. Do not invent missing verses unless the user asks.

## Flexibility parameters

**Allow interpretation when:**
- Minimal style guidance -> use genre conventions
- Ambiguous tone -> most natural reading of the text
- Unclear section breaks -> use repetition and line length as guides
- No vocal preference -> genre defaults (e.g. EDM -> processed vocals)

**Stay strict when:**
- Exact vocal type, BPM, structure, or instruments are specified
- Style must stay under 1000 characters (aim under 950)

## Experimentation notes

Suno results vary run to run. Same prompt can differ. Multiple generations are normal.

**If results are weak:**
- Simplify Style; remove conflicting cues
- Prefer square brackets over heavy parentheses for primary vocals
- Put core lyric tags in the first 3-5 lines of a section
- Generate section by section
- Keep 2-3 tags max per section
- Only then consider an Exclude Styles add-on for a specific recurring failure

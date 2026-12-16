---
name: suno-songwriter
description: Specialized in writing, formatting, and enriching lyrics for Suno AI and other music generation tools. Use when the user provides lyrics or asks for help creating song structure, style tags, and meta-instructions for music AI.
license: MIT
compatibility: Any Agent Skills-compatible client (agentskills.io). Not tied to a single vendor or CLI.
metadata:
  open-standard: agentskills.io
  client-agnostic: "true"
---

# Suno Songwriter

This skill follows the open [Agent Skills](https://agentskills.io/specification) format and runs on any compatible agent. Client-specific installers (e.g. Gemini CLI) are optional packaging only.

## Understanding the Workflow

You will receive **user-provided lyrics and style preferences** as input. Your role is to **preserve the user's lyrics** while **enriching them** with proper SUNO AI formatting, meta tags, and structural elements.

## Input Structure

### What You'll Receive from User:
1. **Raw lyrics** (generally incomplete and for you to enrich, any format, any length)
2. **Style preferences** (genre, mood, vocal type, tempo, etc.)
3. **Optional structural guidance** (verse/chorus indication, energy flow)

### What You Must Output

Always return **three paste-ready code blocks** (plus a fourth only when Exclude is warranted). Use short labels **outside** the fences so the user knows which Suno field to paste into. **Never put field names inside the code blocks.**

**Critical copy-paste rule:** Inside each fenced block, include **only** the text that belongs in that Suno field. Do **not** write `Song Title`, `Title`, `Style`, `Style Block`, `Lyrics`, `Enriched Lyrics`, `Raw Lyrics`, or `Exclude Styles` inside the fences. Those words are labels only, outside the blocks.

Skeleton (labels outside; content inside):

Title:
```
{paste-ready title only}
```

Style:
```
{paste-ready style only; default hybrid; hard max 1000 chars, aim under 950}
```

Lyrics:
```
{paste-ready enriched lyrics only; hard max 5000 chars, aim under 3000}
```

Exclude Styles (omit unless the user asked or a prior run needs a targeted fix):
```
{paste-ready exclusions only; no heading line inside the block}
```

Style modes and templates: [references/style-block.md](references/style-block.md).

## Core Principle: Preserve + Enhance

**DO:**
- Keep the user's exact lyrical content
- Add structural tags ([Verse], [Chorus], [Bridge])
- Insert vocal style meta tags between sections (2–3 tags max per section)
- Add performance notes where appropriate
- Prefer natural line lengths; do not rewrite user lines to hit a syllable quota

**DON'T:**
- Change the user's words or meaning
- Remove or rewrite lyrical content
- Impose rigid structure if user provides free-form lyrics
- Over-tag sections (keep it simple and clear)
- Inject AI-cliché vocabulary into lyrics, titles, or sung ad-libs (see Anti-Cliché Lyric Policy)
- Invent extra verses, bridges, or lines the user did not provide (unless they asked you to write them)
- Use the em dash character (`—`) in titles, Style, lyrics, or sung ad-libs (use commas, periods, colons, or `-` instead)

## Anti-Cliché Lyric Policy (always on when writing songs)

**Always** apply this whenever you write or suggest song titles, Style prose that invents imagery, sung lines, or ad-libs. Read [references/anti-cliche-lexicon.md](references/anti-cliche-lexicon.md) (EN + ES) and run its self-check before finalizing those outputs.

AI lyric defaults (Suno, Udio, ChatGPT-style songwriting) lean on dramatic, abstract, easy-rhyme filler in English and in Spanish (Latin pop melodrama + calqued English clichés). This skill must sound specific and human instead.

**When this applies**
- Any line, title, Style wording, or sung ad-lib **you** invent or suggest (English or Spanish)
- Completing incomplete lyrics when the user asks you to write missing sections
- Choosing Song Title output

**When this does not apply**
- User-authored lyric text: preserve it even if it contains clichés or em dashes
- Square-bracket meta tags (genre/mood tags are fine there; do not sing genre names in the lyrics)

**Hard rules**
1. **Ban (EN)** Hall of Fame crutches: neon, shadows, echoes, whispers, unfold/unfurl, untold/told (as filler), ashes, void, spark/ignite, chains.
2. **Ban (ES)** Hall of Fame crutches: sombras, ecos, susurros, neón, cenizas, latido(s), abismo/vacío, chispa/destello, cadenas, piel (as melodrama filler). Never calque English AI lines into Spanish (no "jungla de concreto", "historias no contadas").
3. **Ban** stock phrases and structural crutches in the lexicon (EN: "break free", `-ight` loops, `X of the Y` titles; ES: "romper las cadenas", `-ar` / `-ión` / `-dad` rhyme loops, stiff neutral-Spanish with no idioms).
4. **Ban** the em dash (`—`) in anything you write for Title, Style, or Lyrics. Prefer commas, periods, colons, or a plain hyphen (`-`).
5. **Sharply reduce** every other overused atmosphere / urban / dramatic-verb / triumph / abstract-emotion word in that file. Prefer concrete nouns, plain verbs, and scene-specific detail. Aim for **zero** reduced-list words; at most one per section if unavoidable.
6. **Spanish register:** match the user's regional voice when known; do not default to telenovela "neutral Spanish."

## Formatting essentials (always)

- `[square brackets]` = meta / structure / instruments / vocal direction (**not sung**)
- `(parentheses)` = ad-libs / vocalizations (**will be sung**)
- NEVER put instrumentals in parentheses (Suno will sing them); use `[Guitar strumming]` instead
- **No foley / cinematic SFX in `[square brackets]`:** Suno ignores non-musical ambient or foley cues (`[Water rushing]`, `[Footsteps]`, `[Radio static]`, `[Wrench clank]`). Keep `[square brackets]` strictly for musical, instrumental, vocal, and structural directions.
- **Multi-character speaker cues:** Never put bare unbracketed names (`Elias:`, `Vespera:`) in `Lyrics` (Suno can accidentally sing them). Always put **character name and Male/Female voice inside `[square brackets]`** (e.g., `[Mara - Fierce Female Alto]`, `[Elias - Male Spoken]`).
- **Standalone `[Instrumental]` sections:** Use dedicated `[Instrumental]` blocks (such as a post-intro heavy riff drop or mid-song `[Guitar Solo]` / `[Cello Solo]` with optional vocal accents like `[Fierce Female Scream]`) for dynamic pacing and breathing room.
- `{curly braces}` appear only in skill templates, never in Suno output

For full examples and pitfalls, read [references/formatting-brackets.md](references/formatting-brackets.md) when placing tags or ad-libs.

## Load on demand

| Situation | Read |
| --- | --- |
| Building Style (modes: hybrid default, narrative, timeline, structured, keywords; Exclude opt-in; char limits) | [references/style-block.md](references/style-block.md) |
| Advanced vocal tags, ALL CAPS, vowel extensions, spoken word, dynamics, multi-pass builds | [references/vocal-techniques.md](references/vocal-techniques.md) |
| Hummed melody / voice-memo to instrumental mapping | [references/vocal-to-instrumental.md](references/vocal-to-instrumental.md) |
| Any songwriting output (titles, Style prose, lyrics you write) - always | [references/anti-cliche-lexicon.md](references/anti-cliche-lexicon.md) |

## Quality Checks Before Output

- **Paste-ready blocks**: Labels (`Title` / `Style` / `Lyrics` / optional `Exclude Styles`) sit outside fences; code blocks contain no field-name words
- **Lyrics Preserved**: User's exact words maintained; no invented extra sections unless requested
- **Anti-Cliché**: No EN/ES Hall of Fame words, banned phrases, English-to-Spanish calques, lazy rhyme loops, or em dashes (`—`) introduced by you; reduced-list words scarce or absent
- **Proper Structure**: Clear section labels with bracket notation inside the Lyrics block only (e.g. `[Verse]`, `[Chorus]`)
- **Vocal Variety**: Different tags for verse vs. chorus
- **Energy Progression**: Logical flow from low to high energy
- **Style Consistency**: Default hybrid Style matches lyrical mood; under 950 chars when possible (hard max 1000); no Exclude unless warranted
- **Lyrics Length**: Under 3000 chars when possible (hard max 5000)
- **No Conflicts**: No contradictory tags (e.g., "slow" + "high energy")
- **Format Correct**: `[Square brackets]` for meta; `(parentheses)` for sung ad-libs only; zero foley/SFX bracket tags; multi-voice cues use `[Character Name - Male/Female Voice]` inside `[square brackets]`
- **Dynamic Pacing**: Dedicated `[Instrumental]` blocks used where the arrangement needs riff drops, solos, or instrumental breathing room
- **Tag Economy**: 2-3 tags maximum per section

## Example: Full Enrichment Process

**User Provides:**
```
Staring at the ceiling at 3 AM
Thoughts racing through my head again
Why can't I just let it go
Why can't I just let you go

Indie pop, emotional, female vocals, 95 BPM, melancholic but hopeful
```

**Your Output:**

Title:
```
3 AM Ceiling
```

Style:
```
Indie dream-pop, emotional female vocal, ~95 BPM.
Starts intimate and dry with soft guitar and pads under the verse; pre-chorus tightens; chorus opens with light harmonies and gentle reverb; outro fades on pads.
```

Lyrics:
```
[Intro]
[Soft Vocal]
[Intimate Vocal Proximity]
[Gentle guitar strumming]

[Verse 1]
[Whispered Verse]
[Melancholic]
Staring at the ceiling at 3 AM
Thoughts racing through my head again

[Pre-Chorus]
[Energy: Medium]
[Emotional]
Why can't I just let it go

[Chorus]
[Energy: Medium]
[Resonant]
[Vocal Effect: Reverb]
Why can't I just let you go

[Outro]
[Vocal Fade]
[Ambient Hum]
[Synth pad sustain]
```

Only the user's four lines appear as sung text; everything else in the Lyrics block is structure/meta tags. No Exclude Styles block in this example (not needed).

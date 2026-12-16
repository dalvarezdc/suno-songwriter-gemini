# Advanced Production Techniques

Load this when enriching lyrics with vocal styling, dynamics, emphasis, spoken word, or multi-pass generation. Still preserve the user's exact lyric words unless they asked you to rewrite.

## Technique 1: Contextual vocal tags

Match tags to lyrical content:
- Love / romance -> `[Sultry]`, `[Intimate]`
- Empowerment -> `[Confident]`, `[Powerful]`
- Sad / reflective -> `[Melancholic]`, `[Hushed]`
- Party / celebration -> `[Euphoric]`, `[Energy: High]`

## Technique 2: Repetition enhancement

If the user repeats phrases, vary tags (not words):
- First instance -> standard vocal tag
- Repeated instance -> add `[Harmonized]` or `[Backing Harmonies]`
- Final instance -> `[Harmony: Yes]` for fuller sound

## Technique 3: Dedicated `[Instrumental]` sections & breaks

Use standalone `[Instrumental]` sections frequently to create heavy openings, breathing room between vocal sections, or high-energy solos (optionally paired with a vocal scream accent):
```
[Intro]
[Acoustic guitar motif]

[Instrumental]
[Heavy Riff]
[Double-Bass Drums]

[Verse 1]
[Emotional]
{USER_LINE_1}

[Instrumental]
[Guitar Solo]
[Fierce Female Scream]

[Verse 2]
{USER_LINE_2}
```

## Technique 4: ALL CAPS for vocal emphasis

Render selected user lines in ALL CAPS with `!` or `?` for louder, more intense delivery. Do not change the words - only casing/punctuation on lines the user already wrote (or when they ask for emphasis).

```
[Chorus]
HOLD THE GATE WIDE OPEN!
WE ARE NOT GOING BACK!
```

## Technique 5: Vowel extension for melodic passages

Elongate vowels with hyphens on existing words (especially choruses):
- `goo-o-o-odbye`, `sta-a-a-ay`, `ho-o-o-old`, `alo-o-o-one`

Only apply to user-provided words; do not invent new lyric lines to extend.

## Technique 6: Spoken word vs. singing

- `[Spoken word]` - general spoken delivery
- `[Narration]` - narrative speech
- `[Spoken verse]` - whole verse spoken
- `[Sprechgesang]` - hybrid speech/song
- Multi-character spoken cue: `[Elias - Male Spoken]` or `[Vane - Calm Male Spoken]`

Results often need multiple generations.

## Technique 7: Directional cues

**Dynamics:** `[Increase intensity]`, `[Crescendo]`, `[Decrescendo]` / `[Fade out]`, `[Build-up]`, `[Drop]`, `[Break]`

**Vocals:** `[Hushed vocals]`, `[Angelic voice]`, `[Guttural vocals]`, `[Clean vocals]`, `[Gentle vocals]`

Keep 2–3 tags max per section.

## Technique 8: Multi-section generation

For complex songs, build in segments:
1. Intro + verse 1
2. Review / refine
3. Pre-chorus + chorus
4. Verse 2, bridge, etc.

Smaller sections are easier to control and keep coherent.

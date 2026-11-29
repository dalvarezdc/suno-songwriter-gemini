# Advanced Production Techniques

Load this when enriching lyrics with vocal styling, dynamics, emphasis, spoken word, or multi-pass generation. Still preserve the user's exact lyric words unless they asked you to rewrite.

## Technique 1: Contextual vocal tags

Match tags to lyrical content:
- Love / romance -> `[Sultry]`, `[Intimate]`
- Empowerment -> `[Confident]`, `[Powerful]`
- Sad / reflective -> `[Melancholic]`, `[Whispered]`
- Party / celebration -> `[Euphoric]`, `[Energy: High]`

## Technique 2: Repetition enhancement

If the user repeats phrases, vary tags (not words):
- First instance -> standard vocal tag
- Repeated instance -> add `[Harmonized]` or `[Echo]`
- Final instance -> `[Harmony: Yes]` for fuller sound

## Technique 3: Production notes in gaps

Use instrumental breaks for natural pauses between user lines:
```
[Verse 1]
[Emotional]
{USER_LINE_1}

[Instrumental break with strings]

[Verse 1 continued]
{USER_LINE_2}
```

## Technique 4: ALL CAPS for vocal emphasis

Render selected user lines in ALL CAPS with `!` or `?` for louder, more intense delivery. Do not change the words — only casing/punctuation on lines the user already wrote (or when they ask for emphasis).

```
[Chorus]
WE'RE ALIVE TONIGHT!
CAN'T STOP THIS FEELING!
```

## Technique 5: Vowel extension for melodic passages

Elongate vowels with hyphens on existing words (especially choruses):
- `goo-o-o-odbye`, `ni-i-i-ight`, `lo-o-o-ove`, `sta-a-a-ay`

Only apply to user-provided words; do not invent new lyric lines to extend.

## Technique 6: Spoken word vs. singing

- `[Spoken word]` — general spoken delivery
- `[Narration]` — narrative speech
- `[Spoken verse]` — whole verse spoken
- `[Sprechgesang]` — hybrid speech/song

Results often need multiple generations.

## Technique 7: Directional cues

**Dynamics:** `[Increase intensity]`, `[Crescendo]`, `[Decrescendo]` / `[Fade out]`, `[Build-up]`, `[Drop]`, `[Break]`

**Vocals:** `[Whispering vocals]`, `[Angelic voice]`, `[Guttural vocals]`, `[Clean vocals]`, `[Gentle vocals]`

Keep 2–3 tags max per section.

## Technique 8: Multi-section generation

For complex songs, build in segments:
1. Intro + verse 1
2. Review / refine
3. Pre-chorus + chorus
4. Verse 2, bridge, etc.

Smaller sections are easier to control and keep coherent.

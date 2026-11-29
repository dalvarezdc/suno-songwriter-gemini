# Bracket, Parenthesis, and Brace Rules

Load this when placing meta tags, ad-libs, or instrumental instructions in lyrics.

## [ ] Square Brackets = Meta Tags / Instructions (NOT SUNG)

Square brackets contain instructions and metadata that Suno interprets but does **not** sing.

**Use for:**
- **Song structure:** [Intro], [Verse], [Chorus], [Bridge], [Outro], [Pre-Chorus]
- **Mood / energy:** [Mood: Uplifting], [Energy: High], [Melancholic], [Euphoric]
- **Instrumental instructions:** [Guitar Solo], [Piano Solo], [Instrumental break], [Strings swell], [Bass drop]
- **Vocal style:** [Vocal Style: Whisper], [Sultry Lower Register], [Shouted Chorus], [Harmonized]
- **Vocal effects:** [Vocal Effect: Reverb], [Vocal Effect: Echo], [Vocal Fade]
- **Performance notes:** [Slow delivery], [Rapid-fire], [Intimate Vocal Proximity]

**Example:**
```
[Verse 1]
[Whispered Verse]
[Melancholic]
Walking through the night

[Chorus]
[Energy: High]
[Harmonized Chorus]
We're alive tonight

[Bridge]
[Guitar Solo]
[Mood: Intense]
```

## ( ) Parentheses = Ad-Libs and Vocalizations (WILL BE SUNG)

Parentheses contain text Suno **will** vocalize/sing.

**Use for:**
- **Ad-libs:** (oh yeah), (hey!), (mmm), (woah)
- **Background vocals / layering:** (cha), (ooh ooh), (echo: "tonight")
- **Vocal reactions:** (ah!), (ooh), (yeah yeah)
- **Pitch guidance:** (G)Beat (G)of (G)the (G)heart — note letters on syllables

**CRITICAL:**
- NEVER put instrumental instructions in parentheses like `(Guitar strumming)` — Suno will sing "Guitar strumming".
- OK: use square brackets instead: `[Guitar strumming]`

**WARNING:** Parentheses can sometimes be treated as background harmonies. For clear primary vocals, use square brackets for structure and reserve parentheses for intentional ad-libs only.

**Example:**
```
[Chorus]
We're alive tonight (oh yeah)
Dancing in the light (woah oh)
Can't stop this feeling (hey!)

[Bridge]
Never going back (never never)

[Verse with layering]
E la cha-cha-cha (cha)
Dancing all night (all night)
```

## { } Curly Braces = Template Placeholders Only

Curly braces appear only in skill instruction templates (e.g. `{USER_GENRE_1}`). They are **not** used in actual Suno prompts.

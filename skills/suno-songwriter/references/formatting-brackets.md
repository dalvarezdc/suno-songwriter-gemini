# Bracket, Parenthesis, and Brace Rules

Load this when placing meta tags, ad-libs, or instrumental instructions in lyrics.

## [ ] Square Brackets = Meta Tags / Instructions (NOT SUNG)

Square brackets contain instructions and metadata that Suno interprets but does **not** sing.

**Use for:**
- **Song structure:** `[Intro]`, `[Instrumental]`, `[Verse]`, `[Chorus]`, `[Bridge]`, `[Outro]`, `[Pre-Chorus]`
- **Mood / energy:** `[Mood: Uplifting]`, `[Energy: High]`, `[Melancholic]`, `[Euphoric]`
- **Instrumental instructions:** `[Heavy Riff]`, `[Double-Bass Drums]`, `[Guitar Solo]`, `[Piano Solo]`, `[Strings swell]`, `[Bass drop]`
- **Vocal style & speaker cues:** `[Vocal Style: Hushed]`, `[Sultry Lower Register]`, `[Shouted Chorus]`, `[Harmonized]`, `[Elias - Raw Male Baritone]`, `[Mara - Fierce Female Alto]`
- **Vocal effects:** `[Vocal Effect: Reverb]`, `[Vocal Effect: Delay]`, `[Vocal Fade]`
- **Performance notes:** `[Slow delivery]`, `[Rapid-fire]`, `[Intimate Vocal Proximity]`

### No Foley / Cinematic SFX in `[ ]`

Suno ignores non-musical sound-effect or foley directions inside `[square brackets]`. Write only real musical, instrumental, vocal, or structural tags.
- **Avoid:** `[Water rushing]`, `[Metal wrench clank]`, `[Footsteps in hall]`, `[Radio static]`, `[Steel door slamming]`
- **Use instead:** `[Heavy Riff]`, `[Double-Bass Drums]`, `[Low Synth Drone]`, `[Cello Ostinato]`, `[Abrupt Instrumental Cut]`

### Multi-Character / Duet Speaker Tags

On duets or multi-character narrative tracks, never put bare unbracketed names (`Elias:`, `Mara:`) in `Lyrics` because Suno can accidentally sing them. Always put **both the character's name and whether it is a Male or Female voice inside `[square brackets]`** so Suno selects the right vocal register.
- **Avoid:** `Elias: Hold the gate.`
- **Use instead:** `[Elias - Raw Male Baritone]` or `[Elias - Male Spoken]` on the line above the lyric, `[Vespera - Quantized Female Soprano]`, `[Duet - Elias (Male) and Vespera (Female)]`

**Example:**
```
[Intro]
[Acoustic guitar motif]

[Instrumental]
[Heavy Riff]
[Double-Bass Drums]

[Verse 1]
[Elias - Raw Male Baritone]
[Dry close vocal]
Three winters working by the concrete gate

[Chorus]
[Energy: High]
[Harmonized Chorus]
Hold the spillway wall!

[Instrumental]
[Guitar Solo]
[Fierce Female Scream]
```

## ( ) Parentheses = Ad-Libs and Vocalizations (WILL BE SUNG)

Parentheses contain text Suno **will** vocalize/sing.

**Use for:**
- **Ad-libs:** `(oh yeah)`, `(hey!)`, `(mmm)`, `(woah)`
- **Background vocals / layering:** `(cha)`, `(ooh ooh)`, `(backing: "hold the line")`
- **Vocal reactions:** `(ah!)`, `(ooh)`, `(yeah yeah)`
- **Pitch guidance:** `(G)Beat (G)of (G)the (G)heart` - note letters on syllables

**CRITICAL:**
- NEVER put instrumental instructions in parentheses like `(Guitar strumming)` - Suno will sing "Guitar strumming".
- OK: use square brackets instead: `[Guitar strumming]`

**WARNING:** Parentheses can sometimes be treated as background harmonies. For clear primary vocals, use square brackets for structure and reserve parentheses for intentional ad-libs only.

**Example:**
```
[Chorus]
Hold the spillway wall (hold the line!)
Standing in the cold rain (hey!)
Three years out and still here (oh yeah)

[Bridge]
Never stepping back (never never)

[Verse with layering]
E la cha-cha-cha (cha)
Moving to the drum beat (drum beat)
```

## { } Curly Braces = Template Placeholders Only

Curly braces appear only in skill instruction templates (e.g. `{USER_GENRE_1}`). They are **not** used in actual Suno prompts.

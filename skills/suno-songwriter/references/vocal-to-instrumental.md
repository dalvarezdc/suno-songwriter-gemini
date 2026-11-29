# Vocal-to-Instrumental Conversion Workflow

Load this when the user has a hummed melody, voice memo, or wants instrumental mapping onto lyrics.

Suno can convert vocal recordings into instrumental tracks, then mix them with custom lyrics.

## When to use

- User has a melody idea but no instrumentation yet
- User wants their vocal/hummed melody as different instruments
- User is prototyping arrangements before finalizing
- User wants instrumental backing for specific sections

## Steps

### Step 1: Simple instrumental prompts

Use clear instructions in square brackets only:
```
[Piano melody following the vocal line]
[Acoustic guitar strumming to match vocal rhythm]
[Soft strings adapting to the vocal melody]
[Synthesizer following the hummed tune]
```

### Step 2: Add dynamics / tone

```
[Soft piano, slow rhythm]
[Powerful strings, dramatic]
[Gentle acoustic guitar, intimate]
[Ambient synthesizer, dreamy atmosphere]
```

### Step 3: Map instrumentals to lyric sections

```
[Intro]
[Piano melody following vocal line]
[Soft, slow rhythm]

[Verse 1]
[Acoustic guitar in background]
{USER_VERSE_LINES}

[Chorus]
[Soft strings swell]
[Add harmonized vocals]
{USER_CHORUS_LINES}

[Bridge]
[Synthesizer solo]
[Ambient, atmospheric]
[No vocals - instrumental only]

[Final Chorus]
[Full instrumentation]
[Layered vocals]
[Energy: High]
{USER_CHORUS_LINES}
```

## Key principles

- Keep instrument instructions simple and clear
- Use [square brackets] for **all** instrumental directions
- Stack descriptors: [Soft piano] + [Slow rhythm]
- Mark instrumental-only vs lyrical sections explicitly
- Useful adjectives: soft, powerful, gentle, driving, ambient, dramatic
- Iterate — Suno adapts vocal melodies inconsistently across runs

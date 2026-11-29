# Suno Songwriter (Gemini CLI packaging)

This repository provides **Agent Skills** that work with any skills-compatible agent. `gemini-extension.json` and this file only help **Gemini CLI** discover the same skills; they do not make the skills Gemini-only.

## Skills

1. **suno-songwriter** — Format and enrich lyrics with Suno AI tags (`[Verse]`, `(ad-libs)`, etc.). Use when the user has raw lyrics or needs a finalized song prompt.
2. **album-concept-designer** — Conceptual albums: world-building, storyline, tracklists, and narrative track specs.

### Workflow

`album-concept-designer` handles conceptualization and raw lyric generation, then hands off technical formatting to `suno-songwriter`.

# Suno Songwriter & Album Concept Designer

Agent Skills for AI music creation — lyric formatting optimized for Suno AI prompts, plus conceptual album design. Skills follow the open [Agent Skills](https://agentskills.io/home) format and work with **any compatible agent** (Claude Code, Cursor, Codex, Gemini CLI, VS Code agents, and others). They are not tied to a single vendor.

## Included Skills

### 1. Suno Songwriter
Formats and enriches lyrics with technical Suno AI tags (`[Verse]`, `(ad-libs)`, etc.). Preserves your lyrics while adding meta tags and structure for music generation.
- **Location**: `skills/suno-songwriter/`

### 2. Album Concept Designer
Creative director for conceptual albums: world-building, storyline, characters, narrative tracklists, Album Bible, and track specs. Hands off lyric formatting to `suno-songwriter`.
- **Location**: `skills/album-concept-designer/`

## Format

Each skill is a directory with a required `SKILL.md` (YAML frontmatter + instructions) and optional `references/`. See the [Agent Skills specification](https://agentskills.io/specification).

```
skills/
├── suno-songwriter/
│   ├── SKILL.md
│   └── references/
└── album-concept-designer/
    ├── SKILL.md
    └── references/
```

## Installation (any Agent Skills client)

Point your agent at these skill directories using whatever mechanism that client supports (skills folder, symlink, install URL, marketplace, etc.).

```bash
git clone https://github.com/dalvarezdc/suno-songwriter-gemini.git
# Then register or copy:
#   ./skills/suno-songwriter
#   ./skills/album-concept-designer
```

Exact install paths differ by product — check your agent's docs for "Agent Skills" or `SKILL.md` loading. Once discoverable, skills activate from their `description` when the task matches (or via your client's explicit skill tool / slash command).

### Optional: Gemini CLI

This repo also ships `gemini-extension.json` so Gemini CLI can load the same skills as an extension. That file is packaging only; the skills themselves remain client-agnostic.

```bash
# Remote install
gemini skills install https://github.com/dalvarezdc/suno-songwriter-gemini.git
gemini skills install https://github.com/dalvarezdc/suno-songwriter-gemini.git --scope workspace

# Or local extension / link
git clone https://github.com/dalvarezdc/suno-songwriter-gemini.git
cd suno-songwriter-gemini
gemini extension add .
# or:
gemini skills link ./skills/suno-songwriter
gemini skills link ./skills/album-concept-designer
```

## Usage

Ask in natural language, for example:

- "I need help with Suno prompts."
- "Let's design a concept album."

Or activate by skill name if your client supports it (`suno-songwriter`, `album-concept-designer`).

## License

MIT — see [LICENSE](LICENSE).

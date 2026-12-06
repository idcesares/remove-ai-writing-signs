# Remove AI Writing Signs

An editing skill for English drafts. It flags recurring writing patterns,
then helps you revise for specificity, the intended register, and the
author’s voice. Use it in a skill-aware editor or follow the passes manually.

## See an edit

**Before:** “The workshop provided a valuable opportunity for students to
revise their ideas based on feedback from peers, fostering collaboration.”

**After:** “Students revised their workshop ideas after getting feedback from
classmates.”

This illustrative edit keeps the original claim and removes the broad praise.
When a draft needs a name, example, or source, ask the author for it.

## Why

Generic drafts often bury the point under vague praise, repetitive structures,
and conclusions that add little. Editing starts by identifying what the draft
actually says and what its reader needs.

Cosmetic cleanup — swapping "delve" for "explore," deleting em dashes,
breaking up triplets — doesn't fix the underlying problem. The text still
smells of significance inflation, false balance, vague attribution, and
trailing -ing analyses that fake depth. This system takes a reconstruction
approach: dismantle the text down to its claims, then rebuild it as a
specific human would write it.

Judge the edit by whether it preserves the claims and sources, fits the
intended audience, and leaves room for the author’s own phrasing.

## How it works

Text flows through one calibration step and five sequential passes:

- **Step 0 — Calibration.** Identify language, genre, length, pattern
  density, and register. Pick a mode (express / standard /
  heavy) and an aggressiveness level. This step exists to prevent
  over-correction, the system's most common failure mode.
- **Pass 1 — Artifact removal.** Strip chatbot residue: conversational
  framing, citation tokens, markup bugs, hidden instructions.
- **Pass 2 — Vocabulary detoxification.** Replace AI-overused words using
  an era-mapped lexicon (GPT-4, GPT-4o, GPT-5+).
- **Pass 3 — Content deflation.** Remove significance inflation, vague
  attributions, notability assertions, and trailing -ing clauses.
- **Pass 4 — Structural reconstruction.** Restore sentence-length
  variation, fix copula avoidance, kill negative parallelisms and forced
  triplets, normalize section structure.
- **Pass 5 — Texture injection.** Add specificity, controlled asymmetry,
  and authorial signals where the genre supports it. Ask the author for any
  missing factual details.

Before producing output, the rewrite is sanity-checked against an
anti-patterns reference that catches over-humanization: manufactured typos,
register violations, voice ventriloquism, and similar failure modes.

## Scope

**English only.** All native variants — US, UK, AU, CA, IE, IN — are in
scope, with the source variant preserved (no anglicizing "colour," no
americanizing "lift"). Non-English input is declined by default, or handled
with limited structural flagging only. PT-BR support is planned for v1.1.

The system is calibrated for six genres: encyclopedic, marketing, academic,
blog/op-ed, technical documentation, and fiction/creative. Each genre has
its own playbook with prioritize / tolerate / suppress notes per pass.

## Repo structure

```
remove-ai-writing-signs/
├── SKILL.md                       operational instructions
├── README.md                      this file
└── references/
    ├── genre-playbooks.md         per-genre calibration (6 genres)
    ├── vocabulary-by-era.md       GPT-4 / 4o / 5+ lexicon
    ├── structural-patterns.md     27 patterns with examples (P01–P27)
    ├── statistical-guide.md       metrics, thresholds, trigram lookup
    └── anti-patterns.md           over-humanization guardrails (AP01–AP10)
```

## Usage

The system is platform-agnostic. Three ways to use it:

**1. As an LLM skill / agent instruction set.**
Drop the directory into a skill-aware runtime (Claude Code, Claude Agent
SDK, Claude.ai skills, or any framework that supports skill-style
discovery via frontmatter). The trigger description in `SKILL.md` activates
the skill on prompts like "make this sound less AI," "humanize this,"
"this reads like ChatGPT," or "clean this up."

**2. As a system prompt.**
Concatenate `SKILL.md` (and any references you want loaded eagerly) into a
system prompt or operator instructions for any LLM — Claude, GPT, Gemini,
open-weight models. The 5-pass architecture works as standalone
methodology.

**3. As a manual editing methodology.**
A human editor can use the references directly. The pattern catalog
(P01–P27), the vocabulary lexicon, the genre playbooks, and the
anti-patterns guardrails are all usable without any model in the loop.

## What v1.0 covers

- 27 structural pattern families adapted from Wikipedia:Signs of AI writing
- Era-aware vocabulary (GPT-4 dominant 2023–2024, GPT-4o 2024–2025,
  GPT-5+ 2025–present)
- 6 genre playbooks calibrating aggressiveness to context
- 10 anti-patterns guarding against over-humanization
- Statistical metrics: burstiness, sentence-length CoV, type-token ratio,
  and trigram repetition. Use these signals to prioritize passages for editing.
- Adaptive output modes (express / standard / heavy) sized to input
- Hidden-instruction defense in Pass 1
- 27-entry high-signal trigram lookup table

## Status

**v1.0 — stable.** English-only, 27 patterns, 6 genres, 10 anti-patterns.

**Planned:**
- v1.1 — PT-BR sibling (own lexicon, structural examples, statistical
  baselines)
- v1.2 — Trigger-description optimization tuned against real usage data

## Sources and credits

The pattern catalog and methodology draw on:

- **Wikipedia: Signs of AI writing** — community-maintained field guide
  that informed the 27 pattern families
- **Kobak et al. (2025)** — quantitative analysis of GPT-era vocabulary
  shifts
- **Juzek & Ward (2025)** — frequency studies of LLM word usage
- **Geng & Trotta (2025)** — copula avoidance and structural markers in
  AI-generated academic writing

## License

[MIT](LICENSE)

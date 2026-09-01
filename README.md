# Hebrew Technical Articles

Write, edit, rewrite, and review long-form contemporary Hebrew technical articles with technical rigor.

The operational instructions are written in English for clearer model behavior. Reader-facing articles are written in Hebrew by default; Hebrew language references and examples remain in Hebrew where translation would weaken the guidance.

This Codex skill is designed for cybersecurity, Windows, Active Directory, infrastructure, reverse engineering, networking, and systems engineering. It helps produce Hebrew prose that reads naturally to a technically experienced Israeli audience while preserving evidence boundaries, uncertainty, and operational detail.

## What this skill does

- Writes technical articles directly in contemporary Hebrew.
- Rewrites translated or AI-sounding Hebrew without flattening the technical meaning.
- Reviews technical claims, sources, terminology, narrative flow, and certainty.
- Distinguishes documented facts, observed results, constructed scenarios, inferences, and engineering proposals.
- Preserves important distinctions such as capability versus access, identity versus permission, and possibility versus guaranteed execution.
- Builds long-form articles around a sustained question, mechanism, investigation, or case instead of a disconnected topic list.
- Uses English where exact product, API, schema, code, or field names improve precision.

## When to use it

Use this skill when you want to:

- Draft a Hebrew cybersecurity or infrastructure article.
- Turn technical research into a publishable Hebrew article.
- Improve Hebrew engineering readability while preserving technical depth.
- Rewrite text that sounds translated, corporate, literary, or generated.
- Review a draft for technical accuracy, sourcing, narrative architecture, Hebrew style, or AI-writing patterns.
- Calibrate an article to a technical publication or a research-oriented editorial standard without copying another writer's voice.

For a small wording change, the skill uses a lightweight edit. For a long article or substantial rewrite, it scales the research, drafting, and review process to the task.

## Installation

### Codex

Clone or download this repository, then place the skill directory under your Codex skills directory:

```powershell
git clone https://github.com/roytoto/write-hebrew-technical-articles.git
Copy-Item -Recurse -Force .\write-hebrew-technical-articles "$env:USERPROFILE\.codex\skills\write-hebrew-technical-articles"
```

On macOS or Linux:

```bash
git clone https://github.com/roytoto/write-hebrew-technical-articles.git
cp -R write-hebrew-technical-articles "${CODEX_HOME:-$HOME/.codex}/skills/write-hebrew-technical-articles"
```

Restart Codex after installing the skill so it can discover the new files.

## Usage

Invoke it explicitly:

```text
Use $write-hebrew-technical-articles to rewrite this draft as a rigorous Hebrew cybersecurity article.
```

It can also be invoked implicitly when the request clearly matches the skill description.

Example prompts:

```text
Use $write-hebrew-technical-articles to turn these notes about Kerberos delegation into a Hebrew research article for security engineers.
```

```text
Use $write-hebrew-technical-articles to review this draft. Report only CRITICAL and HIGH findings, with quoted passages and supporting sources.
```

```text
Use $write-hebrew-technical-articles to rewrite this paragraph in natural Israeli technical Hebrew. Preserve every condition and uncertainty.
```

## Editorial principles

The skill prioritizes:

1. Technical truth and evidence.
2. Clear causal movement and reader understanding.
3. Natural contemporary Hebrew.
4. Precise integration of English technical terms.
5. Resistance to repetitive or formulaic AI prose.

It does not turn a hypothetical scenario into an incident, present a proposal as an existing feature, or upgrade an inference into a guarantee.

## Repository structure

```text
SKILL.md                         Main instructions and workflow
agents/openai.yaml               Codex display metadata and default prompt
references/contemporary-hebrew.md
references/article-modes.md
references/narrative-architecture.md
references/technical-lexicon.md
references/ai-writing-antipatterns.md
references/sourcing-and-style-research.md
references/publication-calibration.md
references/research-provenance.md
references/review-and-quality.md
references/before-after-examples.md
```

The skill loads references progressively. It reads the Hebrew-language and article-mode references for substantial writing work, then loads narrative, terminology, sourcing, publication-calibration, AI-pattern, provenance, example, or review guidance only when the task requires it.

## Scope and limitations

- The skill improves reasoning and writing workflow; it does not replace source verification or expert review.
- Current product behavior, vulnerabilities, standards, and other time-sensitive claims still require up-to-date sources.
- The skill does not invent experiments, incidents, measurements, citations, or personal experience.
- Publication-specific calibration should be requested explicitly and should not reproduce another writer's distinctive voice.

## Contributing

Issues and pull requests are welcome. Useful contributions include:

- Corrections to Hebrew technical usage.
- Better before/after examples.
- New terminology guidance grounded in real Israeli technical usage.
- Review findings from real articles that expose a missing rule or an overly broad rule.

Keep the canonical instructions in `SKILL.md` and place detailed guidance in the relevant file under `references/`.

## Maintainer

Maintained by [roytoto](https://github.com/roytoto).

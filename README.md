# Write Hebrew Technical Articles

A Codex skill for writing, editing, restructuring, and reviewing substantial Hebrew technical articles for an experienced Israeli audience.

The skill's operational instructions are written in English for precise model behavior. Reader-facing articles, headings, captions, and explanations are written in natural contemporary Hebrew by default. Exact product names, APIs, protocol terms, code, schema fields, and established English terminology remain in English when that is how technical readers recognize and search for them.

It is designed for work such as security research, vulnerability analysis, reverse engineering, experiments, systems and infrastructure engineering, hands-on guides, and Digital Whisper-style long-form articles.

## What the skill supports

The skill selects a primary article mode before drafting or restructuring:

- research or investigation;
- vulnerability, malware, or incident analysis;
- experiment or lab report;
- hands-on guide;
- mechanism explainer;
- engineering case study or architecture decision;
- evidence-based technical opinion.

Each mode has a different reader promise and evidence contract. A guide is organized around reproducible checkpoints, while an investigation exposes the reasoning that connects an observation to a conclusion. The skill does not force every subject into the same article template.

It can also:

- rewrite translated, corporate, or AI-sounding Hebrew without flattening technical meaning;
- preserve an author's real choices, uncertainty, friction, and technical voice;
- review claims, sources, terminology, narrative movement, artifacts, and certainty;
- integrate code, output, screenshots, packet captures, traces, tables, and diagrams as evidence rather than decoration;
- calibrate an article to Digital Whisper or strong engineering-blog conventions without copying another author's wording or distinctive voice.

## Evidence discipline

The skill distinguishes among documented facts, observed results, constructed scenarios, assumption-dependent inferences, and unmeasured engineering proposals.

For security and experimental work, it also enforces several practical boundaries:

- **Threat-model boundary:** identify the protected asset, attacker capability, trust boundary, and out-of-scope conditions.
- **Exploit maturity:** distinguish a bug, controlled failure, useful primitive, reliable exploitation, reachable attack path, and demonstrated impact.
- **Source fidelity:** use reimplementations, documentation, and analogies to form hypotheses, but validate target-specific claims against the original artifact, runtime, or first-party fix.
- **Observability:** document what the logger, debugger, emulator, sanitizer, hardware feature, or collection pipeline can and cannot reveal. Missing output is not automatically proof of absence.
- **Independent validation:** when practical, confirm decisive results through a second signal such as a repeated acquisition, cryptographic check, runtime trace, controlled comparison, or official patch.
- **Artifact identity:** record relevant versions, hashes, hardware revisions, configurations, and extraction steps.
- **Code/prose consistency:** a safeguard or result described in prose must appear in the shown code or configuration, or be explicitly identified as omitted from the excerpt.
- **Safety and disclosure:** state authorization, lab boundaries, redactions, data-minimization choices, and disclosure status when operational security material is included.

The skill never invents experiments, incidents, measurements, quotations, citations, personal experience, or command output.

## Hebrew technical language

The skill favors contemporary Israeli technical Hebrew rather than literal translation or artificially formal prose.

It does not invent Hebrew translations. Non-obvious terminology is checked against the contextual lexicon and real usage. When reliable Hebrew usage is unavailable—or when the English term is what readers need to search for—the term remains in English and its function is explained naturally in Hebrew.

Corpus-backed examples include:

| English term | Documented Hebrew usage |
|---|---|
| Privilege Escalation | הסלמת הרשאות |
| Lateral Movement | תנועה רוחבית |
| Reverse Engineering | הנדסה לאחור |
| Attack Surface | משטח תקיפה |
| Remote Code Execution | הרצת קוד מרחוק |
| Serialization / Deserialization | סריאליזציה / דסריאליזציה |
| Memory Safety | בטיחות זיכרון |
| Memory Tagging | תיוג זיכרון |
| Stale Pointer | מצביע מיושן |
| Threat Model | מודל איום |
| Idempotent | אידמפוטנט |
| Canonical / Resolved Path | נתיב קנוני / נתיב פתור |

These mappings are contextual evidence, not a rigid translation table. Product names, official identifiers, code symbols, and established abbreviations are preserved where translation would reduce precision.

## Research and publication calibration

The skill was calibrated using two complementary layers:

- a stratified Digital Whisper corpus of 202 extracted articles, covering 3,615 PDF pages and approximately 687,000 words, selected from an archive spanning issues 1–189;
- 24 complete article reads: two user-selected exemplars, twelve cross-period articles, and ten articles from the three newest issues at the time of the latest calibration.

The two supplied exemplars and representative pages from the recent issues were also inspected in their original PDF layout to evaluate how code, screenshots, tables, and diagrams participate in the argument.

The corpus is used to learn viable Hebrew phrasing, article structures, technical movement, and publication affordances. It is not treated as technical authority. Claims about protocols, CVEs, standards, product behavior, or current recommendations still require primary and up-to-date sources.

The central calibration finding is that there is no single “Digital Whisper voice.” Strong articles differ in tone and structure, but consistently earn their depth through useful artifacts, explicit reasoning, technical specificity, and honest limitations.

## Installation

### Codex on Windows

```powershell
git clone https://github.com/roytoto/write-hebrew-technical-articles.git "$env:USERPROFILE\.codex\skills\write-hebrew-technical-articles"
```

### Codex on macOS or Linux

```bash
git clone https://github.com/roytoto/write-hebrew-technical-articles.git "${CODEX_HOME:-$HOME/.codex}/skills/write-hebrew-technical-articles"
```

Restart Codex after installation so it can discover the skill.

## Usage

Invoke the skill explicitly:

```text
Use $write-hebrew-technical-articles to turn these research notes into a rigorous Hebrew security article.
```

It may also be selected automatically when a request clearly matches its description.

Example requests:

```text
Use $write-hebrew-technical-articles to write a Hebrew reverse-engineering article from these traces and annotated functions. Separate demonstrated behavior from hypotheses.
```

```text
Use $write-hebrew-technical-articles to turn this lab notebook into an experiment report. Preserve the failed runs and explain what the measurement could not observe.
```

```text
Use $write-hebrew-technical-articles to rewrite this guide in natural Israeli technical Hebrew. Keep every command, prerequisite, version boundary, and verification checkpoint.
```

```text
Use $write-hebrew-technical-articles to review this draft for technical accuracy, evidence maturity, terminology, structure, and AI-sounding prose. Do not rewrite it.
```

## How the skill is organized

```text
SKILL.md                              Core instructions, routing, and evidence contract
agents/openai.yaml                    Codex display metadata and default prompt
references/article-modes.md           Contracts for the seven article modes
references/contemporary-hebrew.md     Hebrew syntax, register, rhythm, and English integration
references/narrative-architecture.md  Technical movement and section-level reasoning
references/technical-lexicon.md       Contextual, corpus-backed Hebrew terminology
references/sourcing-and-style-research.md
                                      Source verification and publication research
references/publication-calibration.md Digital Whisper and engineering-blog calibration
references/research-provenance.md     Auditable record of the calibration corpus
references/ai-writing-antipatterns.md Generated-writing failure patterns
references/before-after-examples.md   Positive revision examples
references/review-and-quality.md      Final review and delivery checks
```

The skill uses progressive disclosure: `SKILL.md` loads the shared rules and routes the task to only the references needed for the selected article mode.

## Scope and limitations

- The skill improves research communication and editorial reasoning; it does not replace source verification or domain-expert review.
- Time-sensitive technical claims require current sources.
- A well-written scenario is not evidence that an incident occurred.
- A possible exploit primitive is not a demonstrated attack chain.
- A publication's style is not proof that its technical claims are correct.
- Publication calibration must not reproduce another writer's distinctive wording, joke, analogy, or structure.

## Contributing

Issues and pull requests are welcome. Useful contributions include:

- corrections grounded in real Israeli technical usage;
- stronger before/after examples;
- missing evidence or reproducibility rules exposed by real articles;
- overly broad instructions that should be narrowed;
- terminology additions accompanied by a real usage source.

Keep shared operational rules in `SKILL.md` and detailed, conditional guidance in the relevant file under `references/`.

## Maintainer

Maintained by [roytoto](https://github.com/roytoto).

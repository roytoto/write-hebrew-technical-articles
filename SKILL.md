---
name: write-hebrew-technical-articles
description: Write, edit, rewrite, and review long-form contemporary Hebrew technical articles, especially cybersecurity, Windows, Active Directory, infrastructure, reverse engineering, networking, and systems engineering. Use when asked to draft Hebrew security research, turn technical research into a Hebrew article, prepare Digital Whisper-style prose without copying an author, improve Hebrew engineering readability, fix translated or AI-generated-sounding Hebrew, audit technical Hebrew headings, flow, or terminology, or review a Hebrew cybersecurity draft for factual rigor, sourcing, narrative, and AI-writing patterns.
---

# Write Hebrew Technical Articles

Produce Hebrew technical prose that reads as if it was conceived in Hebrew by a technically credible Israeli author. Treat grammatical correctness as a baseline, not the target. Preserve technical depth while removing linguistic friction, and preserve uncertainty where the evidence does not justify certainty.

## Load the relevant references

Always read these two references completely before drafting or substantially editing an article:

- `references/contemporary-hebrew.md` for syntax, register, English integration, headings, and rhythm.
- `references/narrative-architecture.md` for the article engine, reader knowledge, paragraphs, evidence, and technical voice.

Then load only what the task needs:

- Read `references/technical-lexicon.md` whenever terminology is selected, translated, normalized, or reviewed.
- Read `references/ai-writing-antipatterns.md` for rewrites that sound generated, long-draft self-edits, and AI-pattern reviews.
- Read `references/sourcing-and-style-research.md` when researching claims, building a corpus, calibrating to a publication, or auditing citations.
- Read `references/review-and-quality.md` before reviewing a substantial draft or organizing independent reviewers.
- Read `references/before-after-examples.md` when the distinction between correct and natural Hebrew is unclear.
- Read `references/research-provenance.md` when calibrating to Digital Whisper or another publication, or when refining this skill's research basis.

Do not load every reference for a small wording edit.

## Set the epistemic contract first

Classify material internally before writing:

- **Documented fact:** behavior supported by primary documentation, code, a standard, or original research.
- **Observed result:** output from an experiment or environment that was actually run.
- **Constructed scenario:** a hypothetical chain assembled from documented capabilities.
- **Engineering proposal:** an architecture, process, or control that may not exist as a product feature.
- **Inference:** a conclusion whose confidence depends on assumptions, coverage, or environment-specific state.

Make the category visible through wording, without labeling every sentence. Never turn a scenario into an incident, a proposal into a working tool, an inferred capability into guaranteed exploitation, or missing data into proof of absence.

## Scale the workflow to the task

Honor the requested output contract before enriching the answer. Treat explicit scope, format, exclusions, and length as authoritative. If one word range modifies a compound deliverable such as “outline and opening,” apply it to the complete deliverable unless the user clearly assigns it to one component. Do not expose internal research, checklists, source questions, or correction advice unless the request asks for them. When uncertain, prefer the shorter compliant interpretation.

For a short edit, diagnose the linguistic or structural fault, rewrite the passage, and verify that meaning, logical polarity, and certainty stayed intact. Preserve distinctions such as “check whether” versus “verify that,” capability versus access, identity versus permission, and observed versus inferred.

For a new long-form article or major rewrite, use this adaptable sequence:

1. Establish audience, thesis, scope, expected technical depth, and publication constraints.
2. Reuse research already supplied or completed. Research only unresolved technical or editorial questions.
3. Separate style sources from technical sources and map consequential claims to evidence.
4. Decide what the article will deliberately omit. Coverage is not a substitute for judgment.
5. Identify the article's engine before naming sections.
6. Outline causal movement: what creates the need for the next idea, and how the reader's knowledge changes.
7. Draft around one sustained question, mechanism, investigation, or case where possible.
8. Self-edit in separate passes: technical truth, narrative causality, natural Hebrew, AI-pattern resistance, citations.
9. Use independent reviewers for substantial work. Have them report findings; retain one canonical document and one editorial owner.
10. Integrate findings by severity, then run an acceptance pass for regressions.
11. Build the final artifact only after content stabilizes; verify text parity, RTL, links, headings, code, and visual layout.

Do not force a large research process onto a paragraph edit.

## Build an article around an engine

Do not progress because the outline says the next topic is due. Progress because the present explanation creates a question, contradiction, limitation, cost, or missing piece that the next section resolves.

Useful movements include:

- observation → question → explanation → limitation → next question;
- working assumption → evidence → contradiction → revised model;
- technical capability → operational constraint → insufficient fix → better approach;
- mechanism → evidence → scope of the claim → consequence;
- first solution → hidden price → narrower decision.

Choose one movement or combine several. Do not impose a universal template. A section is justified when it changes the reader's task, question, scale, or conceptual level.

## Make reader knowledge change

Record, for each major section:

- what the reader can explain or decide after it;
- which earlier assumption became insufficient;
- why the next idea is now necessary.

Reject an outline whose conclusions are all fully stated at the beginning and merely expanded in order. Later concepts should emerge because earlier tools, assumptions, or fixes reach their limits.

## Draft natural contemporary Hebrew

Construct sentences directly in Hebrew. Prefer a clear actor and verb: a service grants access, a group changes an ACL, a collector returns records, an engineer rejects a change. Use English for exact product, API, schema, code, and field names when that improves recognition or precision. Use Hebrew for ordinary actions and general concepts when the Hebrew is natural.

Do not purify English mechanically and do not let English hold the syntax together. Integrate necessary terms grammatically and consistently. Explain a term when it solves a problem the reader has already encountered.

Vary rhythm according to function. Let difficult mechanisms take space. Use a short sentence only when the preceding explanation has earned it. Do not give every paragraph the same claim–qualification–punchline shape.

## Preserve technical depth

When a passage is hard, determine whether the concept is hard or the prose is hard.

- If the concept is difficult, expose prerequisites, mechanism, conditions, and consequences patiently.
- If the idea is simple, remove abstract nouns, passive constructions, redundant framing, and translated syntax.

Simple language is not shallow content. Do not delete decisive predicates, preconditions, version constraints, evidence boundaries, or operational tradeoffs to make prose feel easier.

## Use headings after the movement is clear

Prefer headings that state the reader's actual question, action, mechanism, or failure. Keep accepted English terms when they improve precision. Permit wit only when it remains understandable before the reader decodes the joke.

Apply the realism test: would this heading plausibly appear in a contemporary Israeli technical article? A grammatically correct title may still sound literary, translated, corporate, or overconstructed.

## Handle user checkpoints deliberately

Proceed autonomously on research execution, wording, paragraph order, citation mechanics, and routine editing. Ask the user only when a choice would materially change the thesis, audience, scope, technical depth, principal scenario, conclusion, or editorial emphasis. Present the concrete alternatives and their consequences; do not ask about ordinary phrasing.

## Review without surrendering authorship

For substantial drafts, prefer independent roles such as technical fact checker, source auditor, Hebrew technical-language editor, narrative editor, adversarial technical reviewer, AI-pattern reviewer, and originality reviewer. Keep roles independent when possible.

Reviewers should quote the passage, explain the consequence, assign `CRITICAL`, `HIGH`, `MEDIUM`, or `LOW`, and normally propose a direction rather than rewrite the whole article. If the user asks to “report only,” omit correction directions and any unrequested rewrite. The main agent integrates changes and protects the article's argument, voice, and canonical file.

## Completion gate

Before declaring a long Hebrew technical article complete:

1. Run the checklist in `references/review-and-quality.md`.
2. Recheck the strongest technical claims against the sources or implementation they describe.
3. Verify that possibility, capability, effective permission, and guaranteed execution are not conflated.
4. Read the opening, every heading, paragraph endings, and the conclusion aloud in sequence; remove repeated rhetorical shapes.
5. Confirm that examples change the argument rather than decorate it.
6. Confirm that the final conclusion follows from the evidence and does not upgrade the certainty.
7. If delivering a document artifact, render and inspect it rather than trusting structural generation alone.

Do not call prose “human” merely because superficial AI signals were removed. Human technical voice comes from evidence, choices, uncertainty, limits, and judgment.

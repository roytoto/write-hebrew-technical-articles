---
name: write-hebrew-technical-articles
description: Write, edit, restructure, or review substantial Hebrew technical articles for an experienced Israeli audience, including security research, reverse engineering, experiments, hands-on guides, mechanism explainers, engineering case studies, and Digital Whisper-style long-form work. Use when the result must combine natural Hebrew, real technical depth, evidence, code or artifacts, and a recognizable authorial voice. Do not use for ordinary short technical answers or literal translation alone.
---

# Write Hebrew Technical Articles

## Output language is Hebrew

Write the article itself in natural contemporary Hebrew unless the user explicitly requests another language. Instructions, research notes, internal briefs, source maps, and review passes may be handled in English internally, but reader-facing prose, headings, captions, transitions, and explanations must be Hebrew.

Keep exact product names, APIs, code, schema fields, protocol terms, CLI flags, and established English technical terms in English when that is how an Israeli technical reader will recognize or search for them. Integrate them into Hebrew syntax rather than translating them mechanically or allowing English syntax to control the sentence.

Do not invent Hebrew technical translations. For a non-obvious translation, consult `references/technical-lexicon.md` and verify real Hebrew technical usage. If no reliable usage is available, keep the established English term and explain its function in Hebrew. Treat corpus usage as evidence, not automatic authority: do not propagate an old transliteration, a one-off preference, or a spelling error merely because it appeared in print.

## Target outcome

Produce an article that an experienced Israeli reader will want to continue reading and can use. It should sound like a technically credible author explaining something they genuinely investigated, built, tested, debugged, or reasoned through. It does not need to sound neutral, uniform, or polished until the author's personality disappears.

Quality comes from four things working together:

- technical material that reaches the mechanism, command, code, trace, measurement, or design decision;
- a clear route from the question to the evidence and conclusion;
- contemporary Hebrew with natural use of English technical terms;
- authorial presence grounded in real choices, experience, doubt, preference, or friction.

Do not imitate the wording, title, joke, analogy, or distinctive structure of an existing article. Digital Whisper and Medium are calibration corpora that demonstrate the range of viable technical writing, not single voices to copy.

## Choose the article mode first

Before drafting or substantially rewriting, read `references/article-modes.md` and select the primary mode:

- research or investigation;
- vulnerability, malware, or incident analysis;
- experiment or lab report;
- hands-on guide;
- mechanism explainer;
- engineering case study or architecture decision;
- evidence-based technical opinion.

Two modes may be combined, but one must control the article's movement. A guide does not need to behave like a research narrative, and a reference article does not need to hide its structure to create suspense.

When rewriting or reviewing, identify the mode the draft is already trying to be before changing its structure.

## Load only the relevant guidance

For every new article or substantial edit, read completely:

- `references/contemporary-hebrew.md` for Hebrew syntax, register, English integration, rhythm, voice, and headings;
- `references/article-modes.md` for the deliverable contract of the selected article mode.

Then load only what the task needs:

- `references/narrative-architecture.md` for research, investigations, mechanism explainers, case studies, or technical arguments;
- `references/sourcing-and-style-research.md` for research, claim verification, publication calibration, or corpus work;
- `references/publication-calibration.md` when targeting Digital Whisper-like long-form work, Medium-style engineering writing, or another publication family;
- `references/technical-lexicon.md` when choosing, translating, or normalizing terminology;
- `references/ai-writing-antipatterns.md` when rewriting generated prose or running the final pass on a long draft;
- `references/before-after-examples.md` to calibrate toward positive results rather than merely avoiding faults;
- `references/review-and-quality.md` before a substantial review or delivery of a complete article;
- `references/research-provenance.md` only when changing the skill's style basis or calibrating it to a publication.

Do not load every reference for a small local edit.

## Establish an internal brief

Before long-form writing, infer from the request and supplied material:

1. who the reader is and what knowledge may be assumed;
2. what the reader should be able to explain, reproduce, or decide afterward;
3. the question, task, or claim that holds the article together;
4. the decisive technical material: code, log, packet, query, measurement, documentation, diagram, or decision;
5. what is known, observed, inferred, and still open;
6. what the article will deliberately leave out;
7. the threat-model boundary when security is involved: protected asset, attacker capability, trust boundary, and out-of-scope conditions;
8. the appropriate tone: investigative, hands-on, explanatory, critical, or more personal.

Do not expose the brief unless the user requests an outline, plan, or editorial explanation. Ask only when a missing choice would materially change the audience, thesis, depth, main scenario, or conclusion.

## Preserve the evidence contract

Distinguish through wording between:

- documented fact;
- result actually observed;
- scenario assembled from documented capabilities;
- inference dependent on assumptions or coverage;
- engineering proposal that has not been built or measured.

Never invent an experiment, lab environment, incident, number, quotation, personal experience, or result. Do not turn a possible primitive into a proven attack chain, a graph relationship into effective permission, missing output into proof of absence, or a proposal into an existing product feature.

For research or experimental articles, maintain an internal evidence map for consequential claims. For guides, verify versions, prerequisites, commands, and checkpoints. For case studies, separate what happened from the broader lesson inferred from it.

Use a source-fidelity ladder when the target cannot be inspected directly: the original artifact and runtime are strongest; first-party patches or advisories and faithful reproductions come next; compatible reimplementations, documentation summaries, and analogies may generate hypotheses but do not validate behavior in the original target. Record the exact artifact, version, hash, hardware revision, configuration, and normalization or extraction steps when they affect the claim.

Treat the observation mechanism as part of the experiment. State what the logger, debugger, emulator, sanitizer, hardware feature, query, or collection pipeline can reveal and what it cannot. Absence of a signal is not proof that the phenomenon did not occur. Where practical, validate a consequential result with an independent signal such as a repeated acquisition, cryptographic check, runtime trace, controlled comparison, or first-party fix.

Every published safeguard, limitation, and result must agree with the code, configuration, or artifact shown. If an excerpt omits a claimed control, label the omission explicitly. Never describe an illustrative score, synthetic log, or proposed threshold as a measured production result.

## Expose the reasoning loop

When the work is investigative, experimental, or reverse-engineering driven, make the article's local reasoning visible:

1. observation or anomaly;
2. current hypothesis;
3. test or artifact chosen to separate plausible explanations;
4. result and its success criterion;
5. interpretation at the scale the result permits;
6. changed model, next obstacle, or remaining uncertainty.

Do not force every section into this exact sequence, but do not publish a catalog of discoveries with the reasoning removed. Preserve a failure when it reveals an earlier lifecycle stage, invalidates an assumption, changes the tool, or narrows the mechanism. Label bypasses, explanations, and consequences as demonstrated, inferred, or proposed.

For vulnerability research, track the strongest level actually established: bug or malformed state -> controlled failure -> useful primitive -> reliable exploitation -> reachable attack path -> demonstrated impact. Do not silently skip a level.

For timing-sensitive work, record the baseline, synchronization method, relevant sources of jitter, repetition or sampling, and observable success condition. For attribution or multi-sample work, define the classification rule before the results, use a comparison or control where possible, attach confidence, and state collection bias.

## Write with grounded authorial presence

First person, humor, professional slang, direct questions, and playful headings are allowed when they arise from the material. They are not defects to remove automatically.

Useful authorial presence shows one or more real choices:

- why a detail raised suspicion;
- what was tried and why;
- what failed and what changed as a result;
- why one tool was chosen over another;
- where documentation was insufficient;
- which operational cost changed the decision;
- what the author genuinely prefers and under which conditions;
- what was omitted to keep the article focused.

Do not manufacture personality through a fictional scene, a joke in every section, random roughness, or confidence unsupported by evidence.

## Build depth through artifacts

Code, output, screenshots, packet captures, diagrams, and queries are part of the argument, not decoration.

Before an artifact, explain why it is shown and what the reader should inspect. After it, interpret the decisive detail, state its limits, and show what it now allows the reader to understand or do. Do not translate every line into prose and do not leave a screenshot without a conclusion.

For a guide, each execution block should include as appropriate:

- purpose;
- prerequisites;
- action or command;
- expected result or checkpoint;
- why the result matters;
- a common failure or branch when genuinely likely.

Build guides around a progressive checkpoint ladder: smallest observable behavior, local verification, composition into the larger mechanism, and final end-to-end state. For a build-an-X article, declare the supported subset as a contract, reuse one minimal artifact through the stages, and distinguish pedagogical simplification from literal system behavior.

For lifecycle or bootstrap explanations, establish the normal event order before showing the exceptional path. State where observation or instrumentation enters that order, under which versions and privileges, and what signal confirms that the interception happened at the intended stage.

## Edit in three passes

1. **Truth and reproducibility:** claims, sources, versions, conditions, code, output, and conclusion boundaries.
2. **Article shape:** fit to the selected mode, order, depth, transitions, artifacts, and examples.
3. **Hebrew and voice:** syntax, English integration, rhythm, headings, first person, and generative writing patterns.

Do not apply anti-pattern rules mechanically. A list is appropriate in a guide; taxonomy may be the core of a reference article; "בואו נראה" can sound natural once; a playful heading can work after context has been established. The problem is automatic use that does not fit the passage's job.

## Review and delivery

Honor the user's output contract before enriching it. If the user requested a report only, do not rewrite. If the user requested a draft, do not append an internal checklist. If a length was specified, apply it to the complete deliverable.

Before delivering a complete article:

- run the relevant checks in `references/review-and-quality.md`;
- verify that the article satisfies the selected contract in `references/article-modes.md`;
- read the opening, headings, paragraphs around artifacts, and conclusion in sequence;
- verify that the author's voice does not disappear after the opening and that the same rhetorical rhythm does not repeat in every paragraph;
- ensure the conclusion is no more certain than the evidence;
- for formatted documents, inspect RTL, code, links, images, and Hebrew-English boundaries.

A good article does not need to be uniform. It must be credible, useful, technically deep, readable, and clear about why every major section exists.

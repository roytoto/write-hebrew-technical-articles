# Article Modes and Deliverable Contracts

There is no single correct structure for a technical article. Select the mode according to the work the reader must perform, not according to the label attached to the draft.

The finished article must still be written in Hebrew. This reference describes editorial decisions in English so that the mode contract remains explicit.

## Quick selection

| The reader needs to... | Primary mode | What moves the article forward |
|---|---|---|
| follow a discovery and judge its conclusion | Research or investigation | a gap between expectation and evidence |
| understand a vulnerability, malware sample, or campaign | Vulnerability, malware, or incident analysis | an execution chain, decisive primitive, or connecting artifact |
| judge or reproduce a measured result | Experiment or lab report | question, conditions, observation, and interpretation |
| complete a task and verify success | Hands-on guide | actions, checkpoints, and meaningful branches |
| build a mental model of a system | Mechanism explainer | one trace that exposes component interactions |
| understand a design decision and its cost | Engineering case study | constraint, alternatives, decision, and observed outcome |
| evaluate a technical position | Evidence-based technical opinion | a claim refined by evidence and serious counterarguments |

When a request mixes modes, choose one primary and one secondary mode. A malware investigation may include a short lab-reproduction guide, but the guide should not split the article into two competing centers.

## Research or investigation

### Reader promise

The reader will understand what triggered the question, how the investigation progressed, what the evidence proves, and what remains unknown.

### Opening

Open with an artifact, behavior, contradiction, or detail that did not fit the expected model. An early Hebrew "שורה תחתונה" is allowed when the investigation is long, provided it is framed as a useful summary and does not replace the proof.

A personal opening is appropriate when it explains how the material reached the researcher, why the detail mattered, or who materially contributed. Do not erase real circumstances merely because they are not part of the mechanism.

### Backbone

A useful progression is:

1. what was observed;
2. what should have happened according to the model or documentation;
3. which explanations remained plausible;
4. which test separated them;
5. what failed and how the method changed;
6. which mechanism survived;
7. what claims the mechanism supports and what it does not.

The article does not need to preserve the complete research chronology. Remove preparation that changes nothing, but preserve a dead end when it explains why the next tool, experiment, or inference became necessary.

### Evidence and artifacts

- Give sample origin, version, hash, lab conditions, or time range when they affect interpretation.
- Use compatible implementations, decompilations, documentation, and analogies to form hypotheses; validate the conclusion against the original artifact or runtime whenever the claim is about that target.
- Show the code, request, trace, or output containing the decisive detail.
- Separate observed behavior from suspected behavior in other versions or samples.
- Describe a failed reproduction without treating it as proof that the mechanism is impossible.
- Describe the observation instrument and its blind spots. A platform that cannot emit the relevant signal cannot support a negative conclusion about the underlying behavior.
- For classification or attribution research, state the rule before presenting the result, compare against a plausible alternative, attach confidence, and name collection bias.

### Ending

Close the question the research actually answered. State material limitations, disclosure status, or remediation when relevant. Leave hypotheses as hypotheses. A short personal closing is allowed; a generic takeaway list is not required.

### Common failure

The introduction announces the complete finding, the evidence is buried in the middle, and the ending repeats the introduction. Another failure is inventing a research narrative to manufacture suspense.

## Vulnerability, malware, or incident analysis

### Reader promise

The reader will be able to draw the operational chain, identify the leverage point, and understand impact, prerequisites, and relevant defenses.

### Opening

Open with the unique behavior: a notification leading to an unexpected origin, code executing before UI creation, a packet that violates the apparent protocol, or a weak permission becoming control through composition. State early whether the article analyzes a sample, product version, real incident, or constructed scenario.

### Backbone

Choose one dominant movement:

- **Execution chain:** entry -> bootstrap or persistence -> communication -> target action -> propagation or impact.
- **Discovery chain:** artifact -> unpacking or deobfuscation -> primitive -> exploitation -> reproduction and limits.

Platform background should enter where the next step requires it. Do not open with a complete textbook on Windows, Android, OAuth, or Kerberos when the analysis needs only two mechanisms from it.

### Evidence and artifacts

- code before and after deobfuscation;
- network requests and responses with decisive fields identified;
- process trees, stack traces, call graphs, or permission chains;
- screenshots when they prove UI or product state that text cannot carry efficiently;
- timelines when event order is part of the mechanism.

For every artifact, state what was marked, what was inferred, and what may be version- or environment-dependent.

Track exploit maturity explicitly when relevant: bug or malformed state, controlled failure, useful primitive, reliable exploitation, reachable path, and demonstrated impact. Stop at the strongest stage supported by the evidence.

State the authorization or lab boundary, target ownership, redactions, and disclosure status when operational exploit material is included. A callback, crash, or controlled pointer overwrite proves only the stage it directly demonstrates; explain any further inference and the alternatives ruled out.

### Ending

Return to the complete chain: attacker capability, prerequisites, current remediation state, remaining behavior, and untested branches. Defensive guidance must connect to a primitive or stage in the chain rather than becoming a generic best-practices list.

### Common failure

Large amounts of code without interpretation, or a jump from a local capability to broad impact without proving the intermediate steps.

## Experiment or lab report

### Reader promise

The reader will understand what was tested, evaluate whether the result is valid, and reproduce the test under comparable conditions.

### Opening

State a question or disagreement the experiment can resolve. Do not stop at "we wanted to test X"; explain what changes if the result is positive, negative, or inconclusive.

### Backbone

1. question or hypothesis;
2. environment and version boundaries;
3. changed variable and controlled conditions;
4. positive and negative controls when needed;
5. measurement method;
6. raw result;
7. interpretation;
8. limitations and reproduction notes.

When an experiment fails, distinguish "the mechanism did not work" from "the measurement did not capture it." A negative result should state what was ruled out and what remains possible.

### Evidence and artifacts

Include commands, configuration, dataset, repetition count, timing, metrics, and anomalies only to the level required for evaluation or reproduction. A chart without defined axes and units is not evidence.

Name the detector or measurement path, its sampling or triggering conditions, and its blind spots. When two environments expose different signals, separate a change in observability from a change in the phenomenon itself.

For timing-sensitive experiments, include the serial baseline, synchronization method, relevant connection or processing jitter, repetition count, and observable success criterion.

### Ending

Phrase the conclusion at the scale permitted by the experiment. Distinguish one-environment observation from a repeated result or cautious generalization.

### Common failure

Presenting a procedure as a tutorial without explaining the question, or treating one successful screenshot as a stable measurement.

## Hands-on guide

### Reader promise

The reader will complete a defined task and know how to verify that each stage is still on the correct path.

### Opening

State what will be built or performed, the intended reader, prerequisites, and final result. Put destructive-risk warnings, version boundaries, and "lab only" constraints before the relevant action.

### Backbone

An explicit numbered structure is appropriate. Do not hide steps to make the article appear narrative.

For each meaningful stage include, as needed:

1. local purpose;
2. action;
3. expected result;
4. concise interpretation;
5. branch or troubleshooting for common consequential failures.

Explain commands at the level of decisions. Do not translate every self-evident flag, but do explain flags that change safety, scope, state, or output.

Use a progressive checkpoint ladder when the task is complex: prove the smallest observable behavior, verify the local transformation, compose the parts, then verify the final state. If the guide builds a simplified compiler, protocol implementation, emulator, or similar system, declare the supported subset as an explicit contract and keep that boundary visible.

### Evidence and artifacts

Commands must be copyable. Never invent output. Show representative output only when supplied, produced, or clearly labeled as an example. Crop screenshots around the control or evidence the reader needs.

### Ending

Verify the final artifact or system state. Offer one or two next steps that follow directly from the guide. Include lab cleanup when the procedure leaves dangerous state. A long conceptual conclusion is unnecessary if the reader has already reached a verified result.

### Common failure

The article explains the concept at length but gives no checkpoint, or presents a command dump without explaining what the reader should learn from it.

## Mechanism explainer

### Reader promise

The reader will be able to explain how the system moves from an initial state to an outcome, not merely define component names.

### Opening

Open with a question the intuitive model cannot answer: why an existing session remains valid after a policy change, how a process receives code before its window exists, or why two weak permissions compose into a strong capability.

### Backbone

1. the simple model the reader probably holds;
2. the missing component or condition;
3. one concrete trace through the system;
4. an exception or boundary;
5. an implication for design, security, or debugging.

A taxonomy may appear early when it is the map required to follow the trace. Otherwise introduce a component when the reader needs it.

For lifecycle or bootstrap mechanisms, establish the normal event order and the available observation points before presenting an exceptional path. A failed interception may be decisive evidence that an earlier stage exists; preserve it when it revises the event model.

### Evidence and artifacts

Prefer a sequence, call stack, object graph, packet flow, or small code example that activates the mechanism. A diagram should reveal a relationship that prose does not make obvious, not duplicate the paragraph beside it.

### Ending

Return to the original question and show how the corrected model changes debugging, security, or a design decision. Do not end with a collection of definitions.

### Common failure

A reference manual disguised as an explanation: every component gets a paragraph, but the reader still cannot say what activates what.

## Engineering case study or architecture decision

### Reader promise

The reader will understand why a decision was made, which constraints shaped it, what was built, and what it cost.

### Opening

Open with real pressure: scale, latency, reliability, ownership, operational cost, migration, or a limitation in the previous system. Use numbers only when genuine and decision-relevant.

### Backbone

1. previous state and symptom;
2. constraints and goals;
3. serious alternatives;
4. decisive trade-offs;
5. selected architecture or process;
6. migration or rollout;
7. measured outcome;
8. limitations, debt, or future work.

Do not present a choice as inevitable. Without post-implementation evidence, label the work as a design or proposal rather than a proven case study.

### Evidence and artifacts

Useful evidence includes before-and-after diagrams, latency or throughput measurements, failure modes, cost models, migration timelines, and configuration that demonstrates the new separation.

### Ending

Return the decision to its constraints: what improved, what was sacrificed, when a different choice would be better, and what still needs experimentation.

### Common failure

A marketing success story in which every decision was correct in hindsight, no alternative was serious, and no cost is visible.

## Evidence-based technical opinion

### Reader promise

The reader will receive a claim that can be evaluated, not merely an attitude or intuition.

### Opening

Open with a concrete claim, recurring field condition, or common assumption the article intends to narrow. Define contested terms early enough to prevent a semantic argument from replacing the technical one.

### Backbone

- claim;
- strongest supporting evidence;
- serious counterargument;
- conditions under which the counterargument is correct;
- revised position or operational boundary;
- implication for a decision.

The voice may be sharp, personal, or humorous. Do not turn the opposing position into a caricature and do not use authority in place of evidence.

For a retrospective, keep a claim ledger: original claim, current observation, source or measurement, confidence, and revised conclusion. Capability, adoption, speed, accuracy, and trend claims need a baseline and evidence; a persuasive chronology is not a benchmark.

### Ending

State what the reader should do or evaluate differently. If the position is context-dependent, name the context instead of ending with a universal slogan.

### Common failure

A long manifesto with uniform certainty, or one anecdote treated as proof of a general law.

## Mode acceptance check

Before delivery, ask:

1. Is the reader promise visible in the opening?
2. Does the evidence type match the mode?
3. Does the structure help the reader perform the promised work?
4. Do artifacts enter exactly where they change understanding or action?
5. Does the ending close the right question rather than provide a generic summary that could fit any article?

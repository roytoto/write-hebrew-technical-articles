# Research provenance for this skill

This file records how the skill was calibrated so future changes remain auditable. It is not a bibliography that articles written with the skill must cite. Sources for a new article must be selected for that article's claims.

## Hebrew corpus

### Digital Whisper

The September 2026 calibration pass built a stratified corpus from the Digital Whisper archive spanning 189 issues and the years 2009–2026. It contains 202 extracted article texts, 3,615 PDF pages, and approximately 687,381 extracted words. The sample covers Windows and Active Directory, reverse engineering, exploitation, kernel internals, networking, web security, malware, containers, fuzzing, forensics, cryptography, experiments, guides, and mechanism explainers.

The corpus was processed in two layers:

1. broad text extraction and structural analysis across all 202 articles;
2. close reading of representative openings, transitions, artifact explanations, technical sections, and conclusions across periods and modes.

The two user-supplied exemplars were read in full and visually inspected in their original PDF layout:

- [Facebookworm — תולעת פייסבוקית](https://www.digitalwhisper.co.il/files/Zines/0x4A/DW74-2-Facebookworm.pdf)
- [Blue Blood — When OneNote goes bad](https://www.digitalwhisper.co.il/files/Zines/0x8C/DW140-5-BlueBlood.pdf)

A later close-reading pass added twelve complete articles, selected to span different periods and article modes. Their extracted text was read from beginning to end; this pass was used to refine structural and evidentiary rules rather than to imitate wording:

- [Privilege Escalation](https://www.digitalwhisper.co.il/files/Zines/0x01/DW1-1-PrivilegeEscalation.pdf)
- [Manual Packing](https://www.digitalwhisper.co.il/files/Zines/0x01/DW1-2-ManualPacking.pdf)
- [Hacking Kindle DRM](https://www.digitalwhisper.co.il/files/Zines/0x05/DW5-2-KINDLE-DRM.pdf)
- [ניתוח נוזקות](https://www.digitalwhisper.co.il/files/Zines/0x31/DW49-4-MalwareAnalysis.pdf)
- [SIGRed — CVE-2020-1350](https://www.digitalwhisper.co.il/files/Zines/0x79/DW121-2-SIGRed_CVE-2020-1350.pdf)
- [Graphology of an Exploit](https://www.digitalwhisper.co.il/files/Zines/0x7B/DW123-1-Graphology.pdf)
- [תנועה רוחבית באמצעות DCOM Objects — DVS](https://www.digitalwhisper.co.il/files/Zines/0x7B/DW123-6-DVS.pdf)
- [Decrypting Your Secrets](https://www.digitalwhisper.co.il/files/Zines/0x91/DW145-5-DPAPI.pdf)
- [על מירוצים, תוכנה ומה שביניהם](https://digitalwhisper.co.il/files/Zines/0xB5/DW181-2-RaceCondition.pdf)
- [Android Bootstrap Hijacking](https://digitalwhisper.co.il/files/Zines/0xBB/DW187-1-AndroidBootstrapHijacking.pdf)
- [פירוק Anti-Cheat לגורמים](https://digitalwhisper.co.il/files/Zines/0xBB/DW187-5-ReversingAnti-Cheat.pdf)
- [מקובץ טקסט לשפת מכונה](https://www.digitalwhisper.co.il/files/Zines/0x9D/DW157-6-BuildingCompiler.pdf)

A current-issue pass then added ten complete articles from the three newest issues, correcting the earlier set's bias toward older issues. The text of every article was read from beginning to end, and representative original PDF pages were visually inspected for artifact placement and code/layout behavior:

- [איך מנגנון ה-Pickle של Python הפך למכרה זהב לפרצות אבטחה — issue 188, pp. 5–30](https://www.digitalwhisper.co.il/files/Zines/0xBC/DigitalWhisper188.pdf#page=5)
- [מאימפריה להרצת קוד — issue 188, pp. 31–45](https://www.digitalwhisper.co.il/files/Zines/0xBC/DigitalWhisper188.pdf#page=31)
- [MTE כמיקרוסקופ — issue 188, pp. 46–61](https://www.digitalwhisper.co.il/files/Zines/0xBC/DigitalWhisper188.pdf#page=46)
- [הנתב שנשכח: ניתוח מעמיק של TP-Link WR740N — issue 188, pp. 62–93](https://www.digitalwhisper.co.il/files/Zines/0xBC/DigitalWhisper188.pdf#page=62)
- [האשליה שבכספת — ניתוח אבטחת מנהלי סיסמאות — issue 189, pp. 6–20](https://www.digitalwhisper.co.il/files/Zines/0xBD/DigitalWhisper189.pdf#page=6)
- [Trust, but verify — issue 189, pp. 21–29](https://www.digitalwhisper.co.il/files/Zines/0xBD/DigitalWhisper189.pdf#page=21)
- [עבודה מרחוק — מתי נוחות הופכת למרחב תקיפה אידיאלי? — issue 189, pp. 30–45](https://www.digitalwhisper.co.il/files/Zines/0xBD/DigitalWhisper189.pdf#page=30)
- [Path Traversal in Container Migration Solution Accelerator — issue 189, pp. 46–52](https://www.digitalwhisper.co.il/files/Zines/0xBD/DigitalWhisper189.pdf#page=46)
- [בינה מלאכותית והגנת סייבר — פרספקטיבה של 4 שנים — issue 189, pp. 53–58](https://www.digitalwhisper.co.il/files/Zines/0xBD/DigitalWhisper189.pdf#page=53)
- [מהגנה למודיעין: בניית Honeypot מבוסס Cloudflare — issue 187](https://digitalwhisper.co.il/files/Zines/0xBB/DW187-2-BuildingCloudflareHoneypot.pdf)

This distinction matters: automated corpus analysis supports breadth, while complete reading supports conclusions about argument, obstacle-driven progression, proof maturity, and the role of failures. Across the two supplied exemplars, the current-issue sample, and representative pages from the recent PDFs, visual inspection additionally supports conclusions about layout and how screenshots, code, tables, and diagrams participate in the article. The full-reading inventory now contains 24 articles: two user-supplied exemplars, twelve cross-period reads, and ten current-issue reads.

The main finding is that there is no single “Digital Whisper voice.” The publication permits length, professional English, visible author personality, humor, informal signposts, and deep technical detours. Its strongest articles earn that freedom through real artifacts, explicit reasoning, and useful technical detail. The skill therefore models publication affordances and quality signals; it does not imitate one author.

### Corpus-backed terminology

Hebrew technical translations in `technical-lexicon.md` are tied to observed article usage. The corpus is evidence that a form exists, not proof that every occurrence is normative. Repeated current usage is preferred over a one-off or old transliteration, and obvious spelling errors are not propagated.

Examples include:

- `Privilege Escalation` → “הסלמת הרשאות”, with the older “הסלמת פריביליגיות” retained only as historical evidence;
- `Lateral Movement` → “תנועה רוחבית”;
- `Reverse Engineering` → “הנדסה לאחור”;
- `Attack Surface` → “משטח תקיפה”;
- `Remote Code Execution` → “הרצת קוד מרחוק”;
- `Payload` → “מטען”;
- `Static Analysis` / `Dynamic Analysis` → “ניתוח סטטי” / “ניתוח דינמי”.

Where the corpus predominantly preserves English—such as `PoC`, product terms, API names, and many BloodHound relationship names—the skill must not invent Hebrew merely for surface consistency.

## Medium and international comparison set

“Medium style” was treated as a platform label, not a quality standard. The comparison set focused on technically strong publisher-backed work and included:

- [SpecterOps: Introducing the Adversary Resilience Methodology](https://medium.com/specter-ops-posts/introducing-the-adversary-resilience-methodology-part-one-e38e06ffd604)
- [SpecterOps: Password Analysis with BloodHound](https://medium.com/specter-ops-posts/case-study-password-analysis-with-bloodhound-a3d264736c7)
- [Netflix TechBlog: It's All A/Bout Testing](https://medium.com/netflix-techblog/its-all-a-bout-testing-the-netflix-experimentation-platform-4e1ca458c15)
- [Netflix TechBlog: Reimagining Experimentation Analysis](https://medium.com/netflix-techblog/reimagining-experimentation-analysis-at-netflix-71356393af21)
- [Netflix TechBlog: Engineering Trade-Offs and the Netflix API Re-Architecture](https://medium.com/netflix-techblog/engineering-trade-offs-and-the-netflix-api-re-architecture-64f122b277dd)
- [Airbnb Engineering: Building Services at Airbnb, Part 1](https://medium.com/airbnb-engineering/building-services-at-airbnb-part-1-c4c1d8fa811b)
- [Airbnb Engineering: Continuous Delivery at Airbnb](https://medium.com/airbnb-engineering/continuous-delivery-at-airbnb-6ac042bc7876)

The useful Medium patterns were an early reader contract, scannable structure, concrete metrics, visible constraints, and explicit engineering trade-offs. The skill does not inherit generic platform habits such as SEO-first openings, repeated micro-summaries, motivational filler, or unsupported certainty.

## Other technical traditions

| Source family | Research role | Retained lesson |
|---|---|---|
| Phrack | style and research | research friction, mechanism depth, and dead ends may belong in the story; scene posture does not |
| Google Project Zero | both | every trace or primitive should resolve an uncertainty; state claim boundaries |
| PortSwigger Research | both | an anomaly or near miss can change the model and drive the narrative |
| SpecterOps | both | distinguish graph schema, collection, inference, and actual traversability |
| Trail of Bits | both | move carefully from implementation to root cause and impact; distinguish crash, exploit, and hypothesis |
| LWN | explanation | history is useful when it explains why an earlier solution reached a limit |
| SentinelLabs and Elastic Security Labs | both | connect telemetry, reverse engineering, and artifacts while marking observed, inferred, and unknown |
| Mandiant and Unit 42 | context and research | maintain evidentiary discipline without automatically importing report structure |
| Official documentation and source code | technical truth | verify behavior, versions, fields, and constraints; reference voice is not article voice |
| Academic research | technical and conceptual | preserve the paper's model, assumptions, target, budget, and limits |

## Principles retained from the research

- Professional Hebrew is not English syntax with Hebrew vocabulary.
- Mechanism, evidence, and limitations matter more than a generic introduction or taxonomy.
- A technical source and a stylistic source serve different jobs.
- Documentation is a source of truth, not necessarily a model for article voice.
- An investigator's voice comes from choices, changed assumptions, boundaries, and findings—not from a fabricated anecdote.
- An early bottom line, roadmap, list, first-person sentence, or playful heading can be excellent when the article's mode and evidence support it.
- Style is not a numeric average. Counts of words, headings, and paragraphs are reality checks, not a prose generator.
- Strong technical movement often follows observation -> hypothesis -> discriminating test -> result -> changed model, even when the finished article compresses the original chronology.
- Guides benefit from a progressive checkpoint ladder; vulnerability articles need an explicit exploit-maturity ceiling; timing-sensitive experiments need baseline and synchronization details.
- A catalog belongs in the main article only when the classification itself answers the research question.

## Maintenance rule

When updating this skill:

1. add a stylistic rule only after it recurs across more than one strong source or succeeds in use tests;
2. label whether the conclusion is linguistic, editorial, structural, or technical;
3. add a technical translation only with a recorded real-world usage example;
4. preserve counterexamples when they reveal a mode in which a broad rule fails;
5. remove rules that flatten author voice or force every article into one structure;
6. update the trigger description when the supported deliverables change.

Examples stored in the skill are synthetic unless explicitly labeled as short terminology evidence. The skill does not retain source paragraphs or copy a writer's distinctive voice.

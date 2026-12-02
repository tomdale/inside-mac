# Review the documentation as a system

Audit both learning and lookup. Measure the draft against the rules in [SKILL.md](../SKILL.md) and the other reference files; this checklist lists what to look for, and the cited file holds the rule. Report each finding with its severity, the exact heading or passage, the impact on the reader, and a concrete repair.

## Classify findings

- **Blocking:** can cause insecure behavior, data loss, broken production code, or an unusable primary workflow; or includes any zero-tolerance blocker from [content.md](content.md) or [voice-and-tone.md](voice-and-tone.md).
- **Major:** obscures the mental model, the contract, prerequisites, completion semantics, or the common path; or makes prose hard to follow.
- **Minor:** harms consistency, scanning, navigation, or polish without changing likely outcomes.

Mention a strength only when it establishes a pattern worth reusing or offsets a finding.

## 1. Reader contract ([architecture.md](architecture.md), [content.md](content.md))

- [ ] Audience, assumed competence, scope, and exclusions are stated concretely, and prose addresses the reader directly as "you."
- [ ] The preface routes readers with a two-column `What to Read` table (`When you are…` or `If you want to…` and `Read…`), using concrete reader goals in terms the reader already knows and avoiding template category nouns (`invariants`, `contracts`, `extension points`, `observed behavior`).
- [ ] Every reading route matches the document's headings and lists every section each goal needs, including every reference or supporting section that workflow depends on.
- [ ] Cover decks, `About This Book`, and chapter openings state the system's central purpose at high altitude without listing internal variants, union types, or adapters.
- [ ] Applicable runtime, package or API version, platform, and support status are stated where readers act on them (Chapter 1, procedure setup, or reference metadata).
- [ ] Source commits and verification notes live in the project README or metadata file, not in the preface.
- [ ] Narrative, concept, task, and operating chapters open with a bold-lead roadmap (`Read this chapter if:`, optional `Before you begin:` for chapters beyond Chapter 1, optional `In this chapter you will:`), keeping roadmaps focused on reading navigation and placing active setup requirements in Chapter 1 or at the procedure.

## 2. Structure and headings ([architecture.md](architecture.md))

- [ ] Concepts precede the procedures that depend on them, and the common path precedes variants and internals.
- [ ] Concept, task, and reference material are separated at the unit this book uses: inside each chapter when each chapter covers one subsystem, across chapters when one system spans the book.
- [ ] Headings follow one parallel grammar per chapter kind: direct subject titles and parallel noun-phrase H2s in concept chapters, gerund H2s in task chapters, diagnostic topic H2s with symptom H3s in operating chapters, and short lookup nouns in reference chapters.
- [ ] Optional or advanced scope is stated inline at the start of the section itself.
- [ ] No section restates a model or contract defined in another section.
- [ ] Chapters end after their last substantive section, or with an interface summary of linked names. Flag any prose recap.
- [ ] Length is controlled by cutting repetition, boilerplate, stale detail, and enumerations that belong behind source links, never by compressing prose.

## 3. Content and sources ([content.md](content.md))

- [ ] Implementation detail appears only where it explains a contract, a correctness boundary, or an expected failure the caller handles.
- [ ] Narrative holds durable content. Paths, identifiers, and constants appear as links or reference rows only where a reader acts on them.
- [ ] Transient detail (rollouts, migrations in progress, date stamps, transient bugs) is absent. Any active supported migration, version requirement, or feature flag a reader must act on is stated inline with its supported version or flag and no editorial tracking tags.
- [ ] No hand-copied declarations, field lists, status codes, or error enumerations that the source or generated docs define. The entries that matter are explained, and the rest are linked.
- [ ] Source links point to the default branch, or to a commit permalink only where the text depends on specific lines.
- [ ] Claims are stated as facts. No prose quotes or attributes READMEs, design documents, commit messages, or code comments, and none narrates the research.
- [ ] Every claim is verified against source or by running the system, with no unverified claims, hedges ("likely", "probably"), non-verification narration, or epistemic labels and audit badges (`**Inferred:**`, `**Unverified:**`, `**Observed:**`, `**Verified:**`, `**Finding:**`, `**Evidence:**`, `[!INFERRED]`) (zero-tolerance).
- [ ] No obvious bug, oversight, incomplete implementation, or security issue is documented or mentioned as system behavior or a caveat (unless the user explicitly asked to document that defect or advisory); any encountered in source are flagged to the user outside the document with repository and file path (zero-tolerance).

## 4. Concepts ([concepts.md](concepts.md))

- [ ] The opening states the problem, purpose, position in the system, and boundaries.
- [ ] Terms are defined before use, used consistently, and distinguished from their neighbors.
- [ ] Components, ownership, lifecycle, state, and data flow are explained, and invariants and non-goals are explicit.
- [ ] Analogies state where they stop applying.
- [ ] Each figure shows a relationship, has a caption that states its lesson, and has alt text.
- [ ] Figures are legible in the rendered output: labels at about 5.5 pt or larger, sequence diagrams with about five participants or fewer, long chains laid out top to bottom (`flowchart TB`), roughly 12 nodes or fewer.

## 5. Tasks ([task-guides.md](task-guides.md))

- [ ] Each heading states a reader goal, with preconditions and an observable outcome.
- [ ] Procedure-specific accounts, permissions, and versions appear right where the procedure begins.
- [ ] Steps follow the lifecycle, and the first path uses the minimum useful interface.
- [ ] Code includes setup, imports, realistic values, error handling, cleanup, and verification.
- [ ] Examples are verified against the stated runtime and package versions or labeled as pseudocode; test-harness details, capture commands, and CI logs live in the repository README or build notes, outside the published book.
- [ ] Prose after a listing explains decisions and invisible effects, not syntax.
- [ ] Expected failures include recovery and retry safety, and variants follow the default path.

## 6. Reference ([api-reference.md](api-reference.md))

- [ ] Signatures match the canonical source.
- [ ] Each parameter states its domain, default, limits, units, optionality, and mutation or retention.
- [ ] Return values, state changes, preconditions, side effects, ownership, concurrency, and cancellation are covered where relevant.
- [ ] Asynchronous entries distinguish accepted, queued, started, completed, and persisted.
- [ ] Errors give triggers, partial effects, retry safety, and recovery.
- [ ] Availability, deprecation, migration, and feature detection are explicit.
- [ ] See also links connect lifecycle neighbors, alternatives, examples, and recovery.

## 7. Voice and readability ([voice-and-tone.md](voice-and-tone.md))

- [ ] "Must," "should," "can," and "may" have distinct meanings.
- [ ] Requirements state their reason or consequence, and caveats appear at the decision point.
- [ ] Callouts match their meaning; each warning states the consequence and a safer action.
- [ ] Sentences read correctly the first time: no chained conditions, dropped connectives, or headings folded into bold run-in labels.
- [ ] Prose paragraphs make one main claim (flag paragraphs over about 120 words to split by claim).
- [ ] Zero-tolerance blockers from [voice-and-tone.md](voice-and-tone.md) (epistemic markers, audit framing, research narration, documented bugs, em dashes as pauses or reveals, self-certifying stance words, middle-dot chains) are absent; report any single occurrence.
- [ ] Style habits from [voice-and-tone.md](voice-and-tone.md) (impression verbs, polish adjectives, indirect verbs, actorless passives, page tours, colon count lead-ins, stock vocabulary, and negative contrasts) do not accumulate; report clusters and repeated habits.
- [ ] No promotion, blame, moralizing, or "simple" and "easy."

## 8. Navigation and accessibility ([architecture.md](architecture.md))

- [ ] Headings and anchors are stable, descriptive, and searchable, and long pages have an on-page outline.
- [ ] Cross-links say why the destination matters and connect concept, task, reference, and recovery.
- [ ] Compatibility metadata is structured and noted locally where behavior differs.
- [ ] Tables have headers, diagrams do not rely on color alone, and code and callouts use semantic markup.
- [ ] Glossary entries define terms operationally, with See also and Compare links; appendixes contain only reader lookup material.
- [ ] None of the aged practices listed in [SKILL.md](../SKILL.md) appears.

## Write the review

```markdown
## Blocking
- [Heading or line] Problem. Reader impact. Proposed repair.

## Major
- …

## Minor
- …

## Structure recommendation
<Proposed chapter or section order, if restructuring is needed.>

## Verification
- Run the examples under …
- Validate links, schemas, and signatures with …
- Confirm behavior against …
```

When a category has no findings, say so. Separate factual contract errors from editorial preferences.

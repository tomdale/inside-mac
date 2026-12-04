# Plan the documentation

Organize the material so that it works in two modes: read in order to learn, and searched to look something up. Organize around what readers want to do, not around the source tree.

## Record the documentation contract

Before drafting, write down:

- the audience and the competence you assume ([content.md](content.md) sets the default);
- the scope, and what the document deliberately leaves out;
- prerequisites: concepts, tools, permissions, and earlier chapters;
- the environment: package or API version, runtime, platform, and support status;
- outcomes: the tasks a reader can complete afterward;
- reading paths: where each reader starts and goes next.

Explain what the system is for before installation steps or an API inventory.

## Separate concepts, tasks, and reference

The material comes in three kinds, and each has one job:

1. **Concept sections** explain what a system is and why it behaves as it does: purpose, mental model, vocabulary, boundaries, and invariants. See [concepts.md](concepts.md).
2. **Task sections** teach how to reach a goal: common workflows, tested examples, and recovery from expected failures. See [task-guides.md](task-guides.md).
3. **Reference sections** state the contract of each public surface for lookup. See [api-reference.md](api-reference.md).

When a concept section lists every option, or a task section walks through every symbol, move that material to the reference. Move narrative out of reference entries into concept or task sections.

### Choose the unit of separation

The separation applies to a subsystem: a part of the system that a reader learns as one thing. Each chapter of the originals documented one manager, so each chapter had its own concept, task, and reference sections. Choose the unit by the shape of the book:

- When a book documents several subsystems that readers learn independently, give each subsystem a chapter, and separate concepts, tasks, and reference inside that chapter.
- When a book documents one system across many chapters, separate the kinds across the book. Concept chapters come first, then task and operating chapters, then a reference chapter or appendix. A task chapter links to the concepts and the contract it relies on, and a concept chapter has no reference section of its own.
- A large subsystem inside a single-system book can take its own chapter with concept, task, and reference sections when readers learn it on its own.

Repeating all three kinds inside every chapter of a single-system book makes each chapter restate the model and the contract.

### Keep headings parallel and direct

Keep every table of contents at one consistent level of granularity. Give each chapter kind one parallel heading grammar:

- **Concept chapters:** name the chapter directly after its subject (`Event Streams`, `State and Persistence`). Use concise, parallel noun phrases for H2 sections (`Data Containment`, `Idempotent Writes`, `Delivery Guarantees`). Avoid mixing bare single words, full conversational questions (`How Does Routing Work?`), imperatives, and inline code identifiers in the same chapter's H2 list.
- **Task chapters (multi-task book chapters):** use parallel gerund phrases for goal-level H2 sections (`Choosing a Client`, `Uploading a File`, `Testing With Local Fixtures`). A standalone single-task guide uses the procedural headings in [task-guides.md](task-guides.md) (`Before you begin`, `Steps`, `Variations`, `Troubleshooting`).
- **Operating or diagnostic chapters:** group related failures into concise diagnostic topic H2s (`Logs, Metrics, and Ownership`, `Missing and Late Runs`, `Access Refusals and Rate Limits`) and place individual symptoms under H3 headings so the Contents stays scannable.
- **Reference chapters:** use short lookup nouns (`Client Methods`, `HTTP Routes`, `Error Codes`, `Rate Limits`).

### Place advanced and optional material in context

Add a chapter or section for readers who build adapters, plugins, or providers only when such readers exist, and place it after the common path. State who needs an advanced section inline at the start of the section itself ("Most teams use only the default backend. Read the rest of this section if you implement a custom storage adapter."). Do not present a private structure as a supported extension point.

## Close with an interface summary or with nothing

In the originals, the closing "Summary of the X Manager" section was a lookup listing of the manager's constants, data types, and routines. It did not recap the chapter.

End a chapter after its last substantive section. When readers benefit from one place that lists a whole surface, add a **Summary of X** section at the end of a subsystem chapter or as a book appendix. It lists names grouped by kind (types, functions, events, errors, configuration keys), links each name to its reference entry, and gives each at most a one-line description. Generate it from source when the toolchain can.

Do not recap the mental model, the common path, or the invariants in prose, because the reader has just read them. Put guidance about what to read next in the roadmap, or in one sentence at the end of the last section.

## Plan the book

A single-system book follows this outline:

```markdown
# Preface {.unnumbered}

## About This Book
What the system does and what the book covers, in short paragraphs that each
make one point. End with any prerequisites beyond general engineering background.

## What to Read
At most one short lead sentence when it says something the table cannot, then
a two-column table with one row per distinct reader goal giving the shortest
useful route (optional sections state their scope inline at the start of the
section):

| When you are… | Read… |
|---|---|
| Tracing a request from submission to completion | Chapter 1, then Chapters 2 to 4 |
| Adding a configuration option | Chapter 2, then Chapter 5 |
| Debugging a failed job | Chapter 6 |
| Looking up a signature or error code | Chapter 7 and the Glossary |

## Not to Be Confused With   (optional: distinguishes lookalike components or names)
## Conventions               (typographic marks, path prefixes, callout meanings)

# Introduction to <System>
The problem, non-goals, architecture diagram, components and boundaries, and
one complete end-to-end worked example.

# Concept chapters
# Task and operating chapters
# Reference chapter

# Appendixes
Glossary, plus lookup appendixes readers return to across chapters (error index,
limits, configuration keys, CLI summary).
```

A book that covers several independent subsystems replaces the concept, task, and reference chapters with one chapter per subsystem, each separating concepts, tasks, and reference inside the chapter.

Order chapters by dependency or by the reader's workflow, and descend from overview to detail only as far as readers need. Say so when chapters are independent.

### Design the preface and cover last

Draft or revise the cover deck and preface after the chapters are settled. Front matter written right after reading source code copies internal union types, adapter lists, and implementation variants straight into opening summaries. Wait until the chapters exist, state the system's central purpose at high altitude, and test the cover deck aloud as a plain noun phrase answering "What is this system?"

Keep the preface focused on orientation:

- Route readers by concrete goal in the `What to Read` table, addressing the reader directly as "you."
- In `What to Read` and `About This Book`, describe goals and preview chapters with concrete examples in terms the reader already has ("Chapter 5 shows how to add a per-route timeout") rather than template category nouns (`invariants`, `contracts`, `extension points`, `observed behavior`) or internal names not yet defined.
- Record source commits, versions, and verification notes in the repository's `README.md` or metadata file so the preface stays focused on orientation. Include a concise rollout or flag note in the preface only when it changes which chapters a reader needs.
- Keep appendixes limited to reader lookup material such as glossaries, error indexes, limits, configuration keys, and CLI summaries.

## Open every chapter with a roadmap

Open every narrative, concept, task, and operating chapter in a book with a short opening paragraph followed by a bold-lead navigation roadmap before the first `##` heading. Pure lookup Reference chapters may omit the roadmap, and standalone single-task guides open with the task contract in [task-guides.md](task-guides.md). Use bold leads rather than `##` headings so roadmaps do not crowd the table of contents, in these three bands in order:

1. **Read this chapter if:** (required): trigger on what the reader's system, code, or service needs to do, or what failed, rather than vague experience levels like "you are new to X." Follow `**Read this chapter if:**` with two to four sentence-cased bullets ending in periods (keep a leading code identifier lowercase), or place a single capitalized sentence on the next paragraph when there is one condition rather than a one-bullet list. Put notes about later chapters building on this chapter's terms in the opening paragraph, not in a bullet parenthetical.
2. **Before you begin:** (optional): include only when the chapter relies on specific prior concepts beyond the book's introductory chapter. Write direct sentence-cased pointers naming the chapter and the concepts it introduces, ending in periods, using a bulleted list for two or more chapters.
3. **In this chapter you will:** (optional, for substantial multi-part chapters): follow `**In this chapter you will:**` with two to five concrete mechanisms and workflows in chapter order as sentence-cased verb phrases ending in periods. State what the reader will predict, configure, or diagnose without repeating the opening paragraph. Omit on short chapters where the opening paragraph already states the scope.

```markdown
# <Subject>

<One short paragraph: what the subsystem does and where it sits in the system.>

**Read this chapter if:**

- Your service submits asynchronous jobs and tracks their completion.
- A job runs twice or stalls after a worker restart.

**Before you begin:** Read Chapter 2 for authentication tokens and tenant scopes.

**In this chapter you will:**

- Trace a job from submission through claim, retry, and completion.
- Choose idempotency keys that keep retried submissions safe.
- Recover a stalled job after a worker exits mid-run.
```

State optional or advanced scope inline at the start of the section itself. Put book-wide setup requirements (accounts, CLI versions, tokens, permissions) in Chapter 1 and procedure-specific setup right where the procedure begins, keeping roadmaps strictly about reading navigation.

## Control length by cutting redundancy

Do not aim for an arbitrary fixed page count, and never compress prose, strip preface orientation, or cram unrelated subsystems into one chapter to hit a number. Control length by removing repetition, boilerplate, stale detail, and exhaustive inventories that belong behind source links ([content.md](content.md)). Figure legibility always outranks page count ([concepts.md](concepts.md)).

When a project sets a page or word budget, choose the material before drafting: rank candidate topics by reader need, assign each chapter a word budget from the layout's density ([pdf-book.md](pdf-book.md)), measure drafts with `wc -w`, and cut the lowest-ranked topic when a chapter exceeds its budget while keeping remaining prose full and readable ([voice-and-tone.md](voice-and-tone.md)).

## Cross-link by purpose

- Use stable, descriptive anchors and headings that match what readers search for.
- Give long web pages an on-page outline and breadcrumbs.
- Link each term to its definition, each task to the exact reference entries it uses, and each reference entry back to a working example.
- Add **See also** links for prerequisites, alternatives, lifecycle neighbors, and recovery, and say why each destination matters. Avoid generic "related content."
- Keep version and platform metadata in one structured place, and add a local note where behavior differs.
- Keep a glossary for the controlled vocabulary ([concepts.md](concepts.md) covers definitions).

## Check the structure

Confirm that:

- a reader with a concrete goal can find their starting route in `What to Read`;
- an experienced reader can jump directly to a contract;
- the common path appears before advanced variants;
- each section is one kind of material, and the separation follows the unit chosen for this book;
- no context essential to a section has been moved to another document;
- links form loops from concept to task to reference to recovery;
- compatibility and support status are visible where a reader acts on them.

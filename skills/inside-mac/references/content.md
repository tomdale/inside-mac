# Choose what the documentation contains

Decide who the reader is, which facts belong in the document, and how to turn source material into statements the reader can trust. Make these decisions before drafting, and revisit them whenever a chapter starts to accumulate repetition or low-value detail.

## Write for the engineer using or extending the system

The default reader is an experienced engineer who calls the system, configures it, or extends it through its supported extension points. The originals taught application developers to use the system software, and this default keeps that focus.

Give the reader what they need to predict behavior, use the system correctly, and recover from failure. Include an implementation detail only when it does one of these jobs:

- It explains a contract. For example, a call blocks because it waits for a disk flush.
- It marks a correctness boundary, such as what is atomic, what is ordered, or what persists across a restart.
- It causes an expected failure the caller must recognize and handle.

Leave out internal wiring, deployment topology, and runbook inventories that belong to the owning team; link to the team's docs or code where a reader would need them. Write dedicated maintainer documentation only when the user asks for it, state that scope in the roadmap, and prefer links to the team's design documents and code over restating them. Address the reader directly as "you" and state each task plainly.

## Keep summaries at high altitude

In source code, every enum variant, caller type, backend, and adapter sits at the same level of detail. Covers, prefaces, and chapter openings work at a higher altitude: state the system's central purpose in plain terms, and leave secondary callers, extension modes, and implementation variants to the chapters that explain them.

## Keep the document true as long as the design is

Sort each candidate fact by how long it holds, and treat each kind differently.

| Kind | Examples | Treatment |
|---|---|---|
| Durable | Purpose, mental model, invariants, guarantees and non-guarantees, trade-offs, failure modes | Explain in the narrative. |
| Contract | Signatures, options, limits, and errors the system promises | State once, in the reference, and link to it from the narrative. |
| Implementation | File paths, function names, constants, thresholds, internal wiring | Include only when a reader must act on it, as a link to the code or a row in a reference table. The narrative gives the magnitude and the consequence: "The client retries for about a minute and then fails the request." |
| Transient | Rollouts, migrations in progress, date stamps, transient bugs | Leave out. Describe current intended behavior and keep change history in Git. When a reader must act on an active supported migration or a supported release feature behind a flag, state the required step, version, or flag inline without editorial tracking tags or dates. |

## Make behavior complete, and link to inventories

A contract is complete when a caller can predict what happens. For each surface a caller uses, cover its guarantees and non-guarantees, its completion states, ownership and lifetime, errors and recovery, and whether a retry is safe. [api-reference.md](api-reference.md) gives the entry templates.

Lists that source code or generated documentation already define belong to that source. Examples are declarations, field lists, status codes, packet layouts, error enumerations, and configuration tables. A copy made by hand goes stale when the code changes, and the reader cannot tell which version it describes. For such a list:

1. Explain the entries that change what a reader does, such as the two errors that are safe to retry or the one field a caller must set.
2. Link to the definition for the rest.
3. When the document needs the full list and nothing generates it, generate it during the documentation build.

Link to the default branch when the reader should read the current code. Link to a commit permalink only when the text depends on specific lines, such as a walk through the steps of one function.

Reproduce a short extract from source only when reading it teaches something the prose cannot. A grammar, the shape of a call, and a minimal configuration file are good candidates.

## State sources as facts

READMEs, AGENTS.md files, design documents, code comments, commit messages, issues, and transcripts are source material. They are not voices in the document. Work from them in this order:

1. Verify every claim against the code or by running the system. When existing documentation is stale and the code reflects the current intended behavior, follow the code.
2. Document intended behavior only. Unless the user explicitly asks to document a specific defect or security advisory, never document or mention behavior that is obviously a bug, oversight, incomplete implementation, or security issue as system behavior or a caveat, because doing so presents defects as supported behavior or exposes vulnerabilities. When you encounter one in source (including where code diverges from documented intent), omit it from the documentation, flag it to the user with the repository and file path, offer to report or fix it, and continue with your assigned task.
3. State a verified claim as a fact in the document's own voice: "The scheduler retries a failed job three times." Drop attribution to the source file.
4. Restate rationale from comments, commit messages, and design documents in your own words, as part of the explanation. Do not quote comments or project documents in the prose. Put literal values, identifiers, error messages, and log lines that a reader matches against in code font.
5. Omit any claim you cannot verify. Never hedge with "likely" or "probably", narrate what went unverified, or emit epistemic labels and audit badges (`**Inferred:**`, `**Unverified:**`, `**Observed:**`, `**Verified:**`, `**Finding:**`, `**Evidence:**`, `[!INFERRED]`) in reader-facing text, because manuals report verified behavior without making readers grade claims.
6. Keep provenance out of the prose. Write what the system does: "Each snapshot includes the lockfile." (Avoid "Inspecting the snapshot shows that it includes the lockfile.") Record source commits, versions, and verification details in the repository's `README.md` or metadata file, keeping them out of the preface and explanatory prose.

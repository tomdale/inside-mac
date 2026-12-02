# Write with precise, practical authority

Address the reader directly as "you" in instructions and state each task plainly ("To add a configuration key, …"). Make the product, runtime, function, or command the subject when you describe behavior. Write formally enough to be dependable and directly enough to act on.

## Use the core sentence pattern

Build explanations in this order:

1. Define the thing.
2. State what it does or enables.
3. Explain the consequence for the reader.
4. Qualify exceptions where they apply.

```markdown
A session represents one authenticated connection to the service. Create one
before sending requests. Reuse it across requests to preserve connection
pooling, and create a new session when credentials or regions differ.
```

Use one term for one thing. Do not alternate synonyms for variety, and define neighboring terms that readers commonly confuse.

## Choose modal verbs deliberately

- **must**: required for correctness, security, or protocol conformance;
- **must not**: prohibited; state what fails;
- **should**: the recommended default, with legitimate exceptions;
- **should not**: risky or usually wrong, but valid;
- **can**: a capability;
- **may**: permitted, or behavior the system does not guarantee.

Do not use "should" for a hard requirement, or "may" where "can" means capability. When a page repeats "you should," replace the advice with a direct instruction or a table of choices.

## State the rule, its reason, and the consequence

Weak:
> Be careful when reusing this client.

Strong:
> Do not share this client across tenants. It caches the bearer token supplied at construction, so reuse can send one tenant's credentials with another tenant's request.

Weak:
> It is important to await this call.

Strong:
> Await `flush()` before the process exits. The promise resolves after the client flushes queued events to the server, and exiting earlier can discard them.

## Put caveats where decisions happen

Attach each prerequisite, exception, version difference, ownership rule, and failure behavior to the sentence or step it qualifies. Do not collect them in a late "Gotchas" section.

Use callouts sparingly and by meaning:

```markdown
> [!NOTE]
> Optional context that improves understanding.

> [!IMPORTANT]
> A condition required for the procedure to work correctly.

> [!WARNING]
> An action can expose data, corrupt state, or cause an outage. State the
> consequence and the safer alternative.
```

Keep a fact in prose when it fits there, and use a warning only to mark danger.

## Describe observable behavior

Before:
> The framework facilitates robust handling of asynchronous operations.

After:
> The framework retries idempotent requests twice. It rejects the promise after the final failure and preserves the server's status code in `RequestError.status`.

Before:
> Simply run the command to easily deploy your app.

After:
> Run `acme deploy`. The command builds the current project, uploads the output, and prints the deployment URL.

State boundaries plainly. Say what the interface does not do, what an example omits, which versions and environments a claim covers, and whether a behavior is guaranteed, typical, or specific to one implementation. Avoid "obviously," "simply," "easy," "magic," and language that blames readers for unsafe defaults.

## Keep prose readable at any length

Control length by removing repetition and enumerations ([architecture.md](architecture.md) describes how). Packing the same material into fewer words costs the reader more time than it saves on the page.

- Write each sentence so that it reads correctly the first time. Split a sentence that chains several conditions, or one that a reader would need to read twice.
- Keep the connectives that express the logic: "because," "so," "unless," "after," "which means."
- Use a numbered list for ordered stages, a table for comparisons, and a real heading for each section. Do not fold headings into bold run-in labels to save space.
- Keep the reason behind each rule. A rule stated without its reason cannot be applied to a case the writer did not foresee.
- Start task steps with an imperative verb: Install, Create, Call, Verify. Put a controlling condition first: "If the response is `429`, wait…"
- Name the actor. Use active voice when "it," "this," or a passive verb would leave ownership unclear.
- Give each paragraph one main claim, and keep paragraphs short. A prose paragraph over about 120 words usually holds two claims; split it where the claim changes.

## Avoid banned patterns and machine-written phrasing

Readers discount text that sounds machine-written or leaks internal research process, and those habits blur what is being claimed. Treat the first group as zero-tolerance blockers: a single occurrence is a defect. Treat the second group as style patterns to eliminate when they obscure a claim or repeat across a page. Fix an instance by rewriting the sentence to state its claim plainly; swapping in a synonym leaves the pattern in place.

### Zero-tolerance blockers

Never include any of these in reader-facing text:

- Epistemic labels, confidence badges (`**Inferred:**`, `**Unverified:**`, `**Observed:**`, `**Verified:**`, `**Finding:**`, `**Evidence:**`, `[!INFERRED]`), and epistemic or audit vocabulary (`evidence`, `finding`, `observation`, `observed`, `inferred`, `proved`, `certainty`, `corroborate`) used to grade claims or narrate research (keep them only when they are literal terms of the documented system), because manuals state verified behavior without turning documentation into a field study.
- Non-verification narration ("untested on Windows", "not verified") and research provenance ("inspecting the code shows", "the README says so", quoting code comments or design documents), because authoring logs distract from system behavior.
- Obvious bugs, oversights, incomplete implementations, or security issues described as system behavior or caveats (unless the user explicitly asks to document a specific defect or security advisory), because manuals document intended behavior; flag them to the user outside the document with the repository and file path, offer to report or fix them, and continue.
- Em dashes (`—`) used as parenthetical pauses or reveals, because they hide clauses readers scan for; use commas, parentheses, colons, or two sentences.
- Self-certifying stance words (`honest`, `candid`, `frank`, `transparent`) used to vouch for the writer's good faith, because they imply the rest of the text is spin.
- Middle-dot separator chains (`Item A · Item B · Item C`), because they compress distinct links or facts into an unscannable bar; write prose or a list.

### Style patterns to rewrite

Watch for these habits and rewrite them before they accumulate:

- Impression verbs (`reads as`, `feels`, `actually`, `genuinely`); give the observable behavior or measurement.
- Polish adjectives (`subtle`, `clean`, `polished`, `seamless`) on UI or output; state what the code draws or prints.
- Indirect or metaphorical verbs: non-literal `carries` (use `holds`, `has`, `contains`, `shows`), unusual `names` for fields or headers (use `shows`, `states`, `gives`), `gains` for added features (use `adds`, `has`), `gated on` (state the condition or person that waits or decides), `survives` for technical state (state what persists or what the code does), components `owning` tasks (state what the component does), and data moving without an actor ("credentials never travel off the host"; name the program or command that stores or sends them).
- Actorless passives, including `No X is Y` constructions ("No vendor code is bundled"); name the actor unless a passive states a static attribute or counts run results.
- Page-tour sentences ("This chapter explains…", "This section describes…", "The glossary closes the handbook") and rhetorical questions answered by the next paragraph; state the content directly.
- Count lead-ins ending in a colon ("Two things:", "Three notes:") where the list already shows its length, and colons that set up a reveal ("The answer is simple: caching.").
- Negative contrast ("X, not Y"; "not just X, but Y") where readers hold no such misconception.
- Lists of three where the content has one or two items.
- Symmetric sentence pairs built for rhythm over meaning, and aphoristic closing lines that restate a paragraph as a maxim.
- Trailing participles that editorialize (", making it ideal for…", ", ensuring that…").
- A bold lead-in on every bullet; reserve bold lead-in labels for true run-in definitions.
- Absolutes and intensifiers used for emphasis ("only," "exactly," "always," "never," "every," "completely," "real" as in "the real problem") where the claim is not a factual bound.
- Importance markers: "key," "crucial," "critical," "notably," "importantly," "it is worth noting," "note that."
- Drama words: "quietly," "silently" (unless no log or error is produced), "truly," "load-bearing," "under the hood," "the heart of."
- Stock vocabulary: "delve," "leverage," "utilize," "robust," "streamline," "landscape," "navigate," "unlock," "foster," "pivotal," "tapestry," and "land" or "shape" as verbs.
- Stacked "therefore," "thus," and "hence" (for a real consequence, use "so" or no connective).
- Narrative transitions: "This is where X comes in," "Enter X," "Here is why," "In other words," "Let's take a look at…".

## Edit in three passes

1. Contract pass: mark every requirement, recommendation, option, precondition, and consequence, and check each modal verb.
2. Clarity pass: make actors, terms, state transitions, and failure modes explicit, and split sentences that need a second reading.
3. Cutting pass: remove throat-clearing, repetition, promotion, and the patterns above. Keep every reason and every connective that expresses logic.

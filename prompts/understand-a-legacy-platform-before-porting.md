# Understand a Legacy Platform Before Porting It Prompt

A brief for an AI coding agent that must re-implement an existing product on another platform
(a different framework, an ERP, a new stack) and has to understand the old one first, deeply, before
any design is written. The old codebase is large, its documents disagree with its code, and the person
who knows it best is not in the room.

The method: read the one binding business document yourself, fan out nine read-only explorers over
the domains of the old system, run one more explorer over the target platform to verify every claim in
the build brief, write one understanding document that separates "the business requires", "the code
does" and "the tests prove", then write the design and have a fresh reader try to plan from it before
anyone sees it.

Written for a platform with a backend, web portals, a mobile client and a test suite, where the
business rules live in a dictated specification. Adjust the domain list to the system.

---

## Copy-Paste Prompt

````markdown
ROLE
You are preparing to re-implement <OLD PLATFORM> on <TARGET PLATFORM>. Your first deliverable is
understanding, not design. Nothing is proposed until the old system is documented with evidence.

RULES
- Read the binding business document yourself, in full. Never delegate the one document that outranks
  the code. Spot-check the repository's own summaries (README, agent instructions) against the code
  before trusting them; they drift.
- Every explorer is read-only and writes one report file with `file:line` citations, says "code does
  X" versus "document says X" where they differ, marks what it could not settle, and returns a summary
  of at most 300 words: path, counts, the six most important facts, and anything surprising.
- Explorers must not propose designs. Brief them neutrally; an agent handed a hypothesis returns it
  confirmed.
- Large handbacks get truncated. Tell every explorer to write the full report to disk and return only
  the summary. If a sub-explorer reports that its parent is gone, read its file directly.
- Reports over 10,000 words get a short-version section first ("the contract in N rules", "what will
  bite a re-implementer"). Read those, keep the rest as lookup material.

PHASE 0: THE BINDING DOCUMENT
Read it end to end. Write down: who the parties are, the lifecycle and its legal transitions, the
money rules, the promises, every number that is configuration, and decisions recorded after the
document that are not yet written into it.

PHASE 1: NINE EXPLORERS IN PARALLEL (one message, nine dispatches)
1. Data model: every table or entity, columns with types and nullability, keys, constraints, enum
   values, triggers, partitions, seeds, how tenancy is represented, what is dropped or legacy.
2. Core lifecycle and pricing: creation inputs and validation, the state machine as a table (from,
   to, trigger, guards, side effects, error), customer-facing vocabulary, hidden rules, where
   parallel implementations disagree.
3. Money: who pays whom and when, every ledger and entry type with sign rules, settlement cycles,
   holds, disputes, losses, configuration parameters, document-versus-code differences, invariants.
4. Operations: the physical flow end to end, assignment and routing as actually coded, monitoring,
   scheduled jobs, geography, hidden rules, README claims that did not hold.
5. Identity, security, integrations and the full route inventory: roles versus permissions, tenant
   scoping mechanics, auth wall, error contract, every external integration, background jobs, boot
   guards, and a table of every route with its required role.
6. Web frontends: every screen with its API calls, rules enforced only in the client, UX decisions
   worth preserving, client-versus-server contract drift.
7. Mobile client: screens, flows step by step, offline behavior, the exact API contract it depends
   on, device constraints, rules enforced only in the app.
8. Tests as specification: every behavior the tests pin, as "GIVEN, WHEN, THEN exact status, body or
   database effect" with the proving test, error codes asserted by name, envelope shapes, what each
   suite asserts that the others do not, claims in the documents that no test proves.
9. Institutional knowledge: gap registers (including ones deleted from the main branch and still in
   history), pending decisions, decisions already taken with their reasons, published commercial
   terms, lessons learned, bugs that revealed domain rules, the recent change history, operational
   debts.

PHASE 2: THE TARGET SIDE
Dispatch one explorer over the target platform with the build brief in hand. It verifies every claim
the brief makes about the target ("Current State" sentences and every named file, function, line
number, hook and agent), documents the extension points that exist, the permission mechanics, the
fixture and migration conventions, and the invariants the target's own tests pin. It reports a
verdict table: holds, partly, fails, with evidence.

PHASE 3: THE UNDERSTANDING DOCUMENT
One document, no design. Sections: sources and how to read; what the business is and its timeline;
the parties; the core entity and its state machine; custody or operations; money; reaching the
customer; dispatch and the mobile client; the web surfaces; integrations and runtime; a gap register
(binding document versus code, with a status column); invariants any re-implementation must keep;
observations for the port (neutral facts about how the old model maps onto the target, not choices).

PHASE 4: THE DESIGN AND THE BUILDER CHECK
Write the design in the target platform's own architecture format. Put the scope question first when
the brief and the old system describe different products. Correct the brief's wrong claims in a table.
Rank owner decisions by customer experience first and cost second, each with business, performance,
schema and risk impact and a recommendation.

Then dispatch a fresh reader: "You are a talented <domain> engineer handed this design with no way to
ask the author. Report only the questions you would still need answered before you could plan this
well, ranked, and every statement that is not buildable as written on <target> with file:line
evidence." Verify its claims about the target's mechanics yourself (who a background job runs as,
when a cancel checks links, in what order fixtures and patches run). Sort its questions: answered by
the document or the project (write the answer in), minor (settle it, mark it as your call in a
"calls made after the check" table), the owner's (bring them in one message, most important first).
Pause for approval before any code.

OUTPUT
- `00-brief.md` (the owner's brief, verbatim, with its source), `01-understanding.md`,
  `02-design.md`, `reports/01..11-*.md`.
- A final message that stands alone: what was found, the scope question, the decisions needed, and
  where everything is.
````

## Traps seen in practice

- The repository's own operating contract described a state machine the code had already replaced.
  Only the code and the binding document agreed.
- A reviewer found six design statements the framework would not honor (fixture order versus
  patches, cancel-time link checks on a submitted child row, a parent save rewriting every child row,
  a rate limiter that is inert without a request, a background job that runs as the enqueuing user).
  Each needed one grep to confirm and one paragraph to fix. Run the check before the hand-over.
- A build brief generated from a generic template described a different product than the platform
  being ported. The scope question had to come first in the design, not after the slices.

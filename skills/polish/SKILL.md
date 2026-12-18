---
name: polish
description: >
  Polish a codebase by reviewing it in search of simplifications,
  unifications, and reductions in cognitive load.
  Use when: simplifying code, reducing indirection, hunting for
  maintainability wins, reviewing changes/a branch/a project for clarity.
  Invoke only when the user explicitly asks to polish or simplify (e.g.
  /polish) or when an orchestrating skill delegates to it. Do not
  auto-invoke it opportunistically.
argument-hint: "[--interactive] [--scope=changes|branch|project]"
user-invocable: true
disable-model-invocation: false
---

# Polish

Review code in search of simplification. The bar is **semantic clarity**: the code should be crystal clear six months from now, crystal clear while debugging a production bug under pressure, and conceptually clear enough that adding features is obvious. Favor simplifications, unifications, and anything that decreases cognitive load. Avoid overengineering. Eliminate indirection.

Load the `coding` skill before reviewing, from the same install as this skill: `coding:coding` for a plugin install, or the entry next to this skill's directory for a skills-directory install. A same-named copy under another namespace (such as `anthropic-skills:coding`) can be an older version, so never load it. If it is missing, run the review anyway, skip the rules that point at it, and name the gap in the synthesis with a link to its [installation instructions](https://github.com/fgilio/coding-skill#installation).

## Parsing arguments

`$ARGUMENTS` carries the invocation. Resolve two things from it:

1. **Mode.** If it contains `--interactive`, `-i`, or the bare word `interactive`, run in **interactive mode**. Otherwise run in **report mode** (the default).
2. **Scope.** Use the value of `--scope=…` if present: `changes` (the uncommitted diff), `branch` (the current branch's diff against its base), or `project` (the entire codebase). Accept the spelled-out forms too (`the current changes`, `the current branch`, `the entire project`). Otherwise infer the scope from context:
   - `changes` when the repo has uncommitted work.
   - `branch` when the current branch has commits its base lacks.
   - `project` when the request is about the codebase as a whole, or when there is no diff to review.

   Ask only when two scopes fit equally well.

For `project`, use the revision the user names. When none is named, fetch the remote and use the tip of its default branch. If the selected revision cannot be resolved, ask which revision to review. When the checkout differs from that commit or holds other work, review a separate worktree of it, implement there, and leave the checkout untouched. When a comparison needs dependency source, read an installation whose versions match that revision's lock file, and install the dependencies in the worktree if there is none.

State the resolved mode and scope in one line before you begin, with the reason for an inferred scope and, for `project`, the commit under review, so the choice is visible and correctable. For example: `report · project (no diff to review) · origin/main at 4f3a2c1, checkout 6 commits behind`.

## The panel

Analyze the scope in depth, fully end to end, every file in it. When the scope is the entire project and too large for a single pass, shard it: give each persona several subagents, one per slice of the tree, rather than letting one subagent skim everything and call it coverage. A slice bounds what a subagent reads, never where its proposal applies: it names the sites it found, those outside its slice included, and says where it did not search. State in the synthesis what was read in full and what was only surveyed.

Convene the panel. Spawn **parallel subagents**, one per persona, each reviewing the same scope through that person's lens. Otwell, DHH, and Wathan always sit on the panel. Porzio joins only when the scope warrants it (see his entry):

- **Taylor Otwell: does it feel Laravel-native?** Hunts for raw PHP doing what the framework already does: hand-rolled loops instead of collections, string fiddling instead of `Str`, manual guards instead of validation rules or policies, queries that belong in scopes, bootstrapping that fights the framework. The bar is code that reads as if it shipped with Laravel itself. In non-Laravel codebases, applies the same lens to that stack's framework idioms.
- **DHH: is it simple and easy to maintain?** Hunts for needless abstraction and ceremony: layers that exist "just in case", speculative flexibility, patterns imported without earning their keep, three concepts where one would do. Prefers deleting code over organizing it. A control, mode, limit, or distinct state counts as removable only when the finding names what it exists for and shows that nothing needs it. Otherwise its removal is a product question. The bar is code a maintainer can change confidently months from now without archaeology.
- **Adam Wathan: does it speak the language of the system?** Hunts for semantic drift: names that don't match the domain vocabulary, one-off solutions where the codebase already has an established pattern, near-duplicates that should collapse into an existing convention. The bar is code that looks like it was written by the same hand as the rest of the system.
- **Caleb Porzio: is the frontend built the way we build frontend?** Owns everything Livewire, Flux, and Alpine: component boundaries and communication, state living where it belongs (server-side vs Alpine), Flux components over bespoke markup, a sprinkle of Alpine over a heavyweight solution. The bar is a frontend a backend developer can follow. Spawn this persona only when the scope contains relevant files (Livewire components, Blade views, Alpine or other frontend code). Skip it otherwise and note the skip in the synthesis.

A persona subagent starts with a fresh context and does not see the `coding` skill loaded above, so tell each one to load it before reviewing.

Correctness is out of scope. Tell each persona subagent to report no bugs, and to trace races, failure paths, or edge-case inputs only where it compares a proposal with the code it replaces.

Product decisions are out of scope too: where the product offers an action and which limits and controls exist belong to the product's owner. Tell each persona subagent to raise one as a question, with a recommendation and the trade-off, never as a simplification. Which class or module owns the code stays in scope. Copy a user reads is in scope only where a written rule covers it, such as the `coding` skill's Error Messages section.

Tell each persona subagent to also flag **comment and prose noise**, not only code: comments that restate a documented convention, narrate what the next line plainly does, recount history (biography), or sit in a header block when they explain one specific line. Also flag lines in CLAUDE.md or AGENTS.md that restate what a check already enforces. Apply the `coding` skill's comment and agent-instruction rules as part of the review.

The panel also **traces related interfaces** when a change introduces or alters an interface, data representation, or responsibility. Apply the `coding` skill's Coherent Interfaces section to the affected flow. Wathan owns the trace, DHH challenges added abstractions, and Otwell or Porzio checks framework and component ownership. Use the existing panel, not a separate review round.

Follow dependencies far enough to establish the contract without turning a branch review into a project-wide redesign. Each traced flow returns either a concrete proposal or a short no-change verdict with the reason. Do not force a finding or pad the final report with no-change verdicts.

Each subagent returns concrete, file-specific findings, not platitudes. Each finding should name the file/symbol, the problem (what costs clarity or adds cognitive load), the proposed simplification, every site it applies to, affected consumers, the external contracts that must keep working, and any other finding its fix requires.

**A finding proves its behavior claim.** Each one states one of:

- `unchanged`, with the reason. When one implementation replaces another, the reason is the evidence that the `coding` skill's Prove equivalence rule asks for.
- `changes:`, with what the code does today, the line that shows it, and what a user, an operator, or a caller sees after.

When a proposal depends on what the code does at run time, establish it from a caller that reaches the code. Cut a claim the evidence does not support, and drop a finding left without a reason.

```text
DON'T: Delete the app's `TrimStrings` middleware, the framework ships one. Behavior: unchanged.
DO:    Replace the app's `TrimStrings` middleware with the framework's. Behavior: changes: the subclass's `$except` leaves out `current_password` and the bootstrap adds no exception, so that field is trimmed today (`app/Http/Middleware/TrimStrings.php:14`, `bootstrap/app.php:22`). The framework's list leaves it untrimmed (`Illuminate\Foundation\Http\Middleware\TrimStrings::$except`).

DON'T: Move the retry into `InvoiceClient::send()`. Behavior: changes: a failed request is sent five times.
DO:    Move the retry into `InvoiceClient::send()`. Behavior: unchanged. Its only callers wrap the same request in the same `Http::retry(5, 100)` (`SendInvoice.php:27`, `SyncInvoice.php:41`).

DON'T: Reword the log line in `logFailedResponse()`.
DO:    Delete `logFailedResponse()`. Behavior: unchanged. Its only call is guarded by `$response->failed()`, and `Http::retry(5, 100)` throws before it returns a failed response (`SendInvoice.php:27`).
```

## Synthesis

Synthesize the panel's reviews into a single prioritized list of **changes**. A change is one simplification applied at every site it has, wherever those sites sit in the tree. Merge the findings that propose it, across personas and shards, and finish the search for its sites before recommending it. Lead with the changes that remove the most cognitive load. Call out anything where the personas disagree and say which way you lean and why.

Say how the changes relate:

- One change **requires** another, or makes it **unnecessary**. Say so on both.
- Two changes **edit the same file**. Name the file on both.
- Name the changes that can land in parallel. The `coding` skill's Landing Changes section says when.

Reconcile related naming and ownership proposals into one consistent design before presenting them. Show the final vocabulary together, not several conflicting local renames. Before presenting a change marked `unchanged` that replaces one implementation with another, read the lines its reason cites, and restate its behavior when they do not show the match. When they do not settle it, say so and do not recommend the change. Check the claim again too when the reconciled proposal differs from the one a persona checked. State each change's behavior (`unchanged`, or what a user, an operator, or a caller would see differently) instead of treating it as mechanical cleanup. List the product questions apart from the findings. Drop a finding whose problem is that the code is wrong now (it fails, races, or breaks a contract). No output mentions it.

## Report mode (default)

Present the synthesized findings. **Do not write any code.** End with the prioritized list so the user can pick what to pursue next.

## Interactive mode (`--interactive`)

After presenting the synthesized findings, confirm each point with the user, one decision at a time, grouped sensibly. Ask through the session's question tool when it has one. Assemble the confirmed changes into a plan together. When the plan needs several pull requests, it is the list that the `coding` skill's Landing Changes section asks for, and the user confirms it before the first edit and again when the cut changes. Then **implement the agreed plan**. Skip anything the user declines, and hold every change that requires it. Skip a change that an earlier pull request of the plan already delivered. Report what was skipped or held, and why.

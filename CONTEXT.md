# Context Monitor — Project Context

## What this project is

A developer tool that analyzes the quality of Claude Code conversation context.
Its north star is **teaching the developer to build context that is effective for the task**:
as small as possible, as dense with relevant information as possible, as free of bloat as
possible. It does this by diagnosing the context against the [Current intent] — surfacing the
parts that help that goal, the parts that work against it, and concrete actions to improve the
bad parts.

The analogy: ESLint for context. It does not block anything; it teaches. Like ESLint, it does
not hand you a uniform score for every line. The analysis is exhaustive (every part of the
context gets an [Assessment]); the _display_ is selective (only the notable ones become
[Finding]s the user sees). See [Top-down diagnosis] for the approach.

---

## Glossary

**Context window**
The full set of information sent to the LLM on each turn: conversation history, tool outputs,
file reads, system prompt, and assistant responses accumulated so far in the session.
_Not_ a documentation file — this is the runtime input the model sees.
Note: the linter cannot observe this directly — no Claude Code hook exposes the assembled
window. It is _approximated_ by parsing the [Transcript] from the most recent
[Compaction boundary] forward. The approximation omits the system prompt (never logged)
but otherwise covers the live chunks.

**Compaction boundary**
The point in the [Transcript] where Claude Code last compacted the conversation — replacing
prior raw turns with a generated summary entry. The live context window is everything from
this boundary forward (the summary entry plus all later turns); everything above it has been
evicted and is no longer seen by the model. The linter analyzes only from the most recent
boundary to the end, and **ignores** the raw turns above it. The summary entry itself is
treated as an ordinary chunk and rated like any other (a bloated summary is real waste).
The `PreCompact` / `PostCompact` hook events (and `SessionStart` with `source: "compact"`)
signal that a compaction just occurred, but the boundary is located by parsing the transcript.
Boundary marker (confirmed on a real transcript): entries carry an `isCompactSummary`
field; the most recent `isCompactSummary: true` entry is the boundary. Undocumented
transcript-format detail — isolate the parser and version-guard it.

**Top-down diagnosis**
The analysis _approach_. Rather than scoring every [Context chunk] bottom-up and aggregating,
the linter starts from one whole-context question — **"is this context good for the
[Current intent]?"** — and decomposes downward into the parts that contribute to that goal and
the parts that work against it. The decomposition is scale-agnostic: a contributing/offending
part may be a single chunk, a region of chunks, or the whole window. This dissolves any fixed
"unit of analysis" — the unit is the [Finding], at whatever span fits.

**Assessment**
The internal evaluated unit of the [Top-down diagnosis], produced **exhaustively** — the
[LLM judge] segments the entire context into assessments that together partition it completely
with no gaps. (Name provisional; the user floated "element" — kept as "Assessment" to avoid
collision with [Context chunk], since this is the _verdict on_ a part, not the part itself.)
Assessment spans are **judge-defined**, not parser-defined: they may be smaller than a chunk,
equal to a chunk, span multiple chunks, or straddle a chunk boundary. The only constraint is
**contiguity** — each span is a contiguous range of the assembled context. The judge decides
the segmentation in a single pass over the full context.
Each assessment has:
- a **span** — the **verbatim text excerpt** the judge extracted from the context. No coordinate
  system; the text itself is the reference. Display shows it collapsed (expandable if long);
  the user recognizes it visually. Precise in-window highlighting is deferred.
- a **polarity** — _positive_ (pulling its weight), _neutral_ (unremarkable, present but
  not hurting), or _negative_ (bloat, noise, staleness, irrelevance);
- an **impact/magnitude** — _how much_ this part helps or hurts; this is the dial that decides
  what gets surfaced (see [Finding]);
- a **why** — one sentence explaining the judgment;
- for _negative_ assessments, a **suggested action** — the seed for a [Suggestion]: e.g.
  _irrelevant → remove it_, _too long → compact it_ (see [Compaction opportunity]).
The full set of assessments is the complete internal picture and the substrate for aggregate
metrics — [Context health] is computed from all of them, not from the displayed subset.
[Compaction opportunity] is an assessment whose suggested action is "compact."
_Deferred: mapping a span's text back to a precise location in the live context window for
in-editor highlighting. Not needed for MVP — visual recognition is sufficient._

**Finding**
A _display_ concept: an [Assessment] selected to be surfaced to the user. Analysis is
exhaustive (all three polarities, full partition); display is selective — initially the
highest-impact _negative_ assessments (worst offenders) and standout _positive_ ones (teaching
cuts both ways). _Neutral_ assessments are available but rarely surfaced. The selection
threshold — how much is "enough vs. too much" — is a deferred tuning knob, not fixed now.

**Context chunk**
One discrete piece of the context window: a single user message, assistant response, tool call,
tool result, or file read. _A_ unit a [Finding] can point at — but not the only one (a finding
may span a region or the whole window). See [Top-down diagnosis].

**Suggestion**
A corrective action produced in Step 3 from a negative [Assessment]. Two kinds:
- **Immediate action** — something the user can do to their *current* context right now:
  e.g. "remove this section," "compact this region before proceeding."
- **Process suggestion** — advice for *next time*: e.g. "use a worktree so only the final
  context merges back into the main branch." Cannot fix the current context; teaches a
  better habit for the future.
Both surface in the [Finding] display alongside the span and rating. The distinction is
visible to the user: immediate actions are about now, process suggestions are about future
behavior. A finding may have one or both kinds.

**Compaction opportunity**
A _negative_ [Assessment] whose [Suggestion] is "compact this region." The judge identifies
a span (typically behind a goal the [Current intent] has moved off of) whose token footprint
dwarfs its _durable value_ — the back-and-forth detail is dead weight, only the conclusion
is still needed. The immediate-action suggestion: compact the span down to its conclusion.

**Context linter**
This tool. Reads context chunks, scores each one for relevance to the [Current intent],
and emits color-coded feedback. Named by analogy to code linters (ESLint, Pylint).

**Current intent**
The relevance anchor: the user's _active objective_, against which every [Context chunk] is
judged. The most recent substantive user request, read in the context of the conversation
that produced it. Replaces the earlier fuzzy term "last user question."
- **Substantive** — states or refines a goal. Excludes bare acknowledgments/confirmations
  ("yes", "ok", "option 2") and excludes `tool_result` turns (user-role in the transcript but
  machine-authored, not a human goal).
- **Active** — not yet satisfied or abandoned. A request answered in a single turn (e.g. a
  quick "what's our DB pool size?" mid-task) is closed and does _not_ become the anchor; the
  prior open goal resumes.
- **Read in context** — references and dependencies are resolved. "Now add tests" is
  understood as "add tests _for what we just built_," so context the goal genuinely depends on
  stays relevant while context it no longer needs decays.
- **Singular and current** — when a new substantive request supersedes the old, the anchor
  moves. No formal goal stack; supersession is the [LLM judge]'s call.
Determining "active" and "depends-on" is owned by the [LLM judge] (holistic read of the
transcript), not a mechanical last-message rule — the judge already evaluates each chunk, so
it owns the anchor too. No special decay machinery for superseded goals: their chunks are
simply judged against the new Current intent and naturally rate lower.

**Chunk metrics**
Pre-computed statistics about a context chunk, gathered before LLM evaluation:
token count, character length, chunk type, and similar structural facts.
Used both as input to the LLM judge and as the basis for cost accounting.

**Relevance rating**
The polarity + why of a chunk-span [Assessment]: a per-chunk qualitative judgment produced by
the [LLM judge], one of `very bad` | `bad` | `okay` | `good` | `very good`, plus one sentence
explaining _why_. (Previously called "relevance score" — renamed to reflect the non-numeric
scale.) Every chunk gets one (analysis is exhaustive); only notable ones surface as [Finding]s.
The judge returns a **structured object** (not a plain string): `{ rating, why }` — a typed
envelope that can grow new fields without breaking callers. No additional factor fields for now;
add them only once real transcripts surface patterns worth encoding.

**Cost efficiency**
A derived metric: relevance rating relative to the token cost of the chunk.
Answers "was this chunk worth its price?" rather than just "was it relevant?"

**Context health**
The whole-context verdict: the [LLM judge]'s holistic answer to "is this context good for the
[Current intent]?" Produced in the same call as the span [Assessment]s, with the [Occupancy]
metrics passed as additional input. Requires both signals — span ratings alone miss structural
problems (context too full, too many tools loaded, CLAUDE.md too large) that only occupancy
reveals. This is where session-level feedback lives, distinct from any individual span.
Uses the same five-point scale as [Relevance rating]: `very bad | bad | okay | good | very good`.
_Whether it surfaces as one grade or separate sub-signals — deferred until real transcripts
are available._

**Intent summary**
The judge's interpretation of the [Current intent], displayed at the top of the results panel
before [Context health] and [Finding]s. Its purpose: put the user and the judge on the same
page. If the judge has identified the wrong active goal, all findings below are suspect — the
user can spot the misalignment immediately and discount or debug the results accordingly.
Concise: one or two sentences stating what goal the judge believes is active.

**Occupancy**
Structural metrics about the live context window, computed mechanically in Step 1 (no LLM).
Captures: total tokens used, percentage of the model's context window consumed, and
[Fixed overhead] size. Passed to the [LLM judge] alongside the assembled context so that
structural problems — context too full, too many tools loaded, CLAUDE.md too large — can
inform [Context health]. These signals cannot be derived from span [Assessment]s alone.

**Fixed overhead**
The portion of the live window the linter cannot see in the [Transcript]: the system prompt
plus tool schemas. Not rated for relevance (out of scope — it is fixed scaffolding the user
cannot tune per-turn), but accounted for in cost. Recovered as a **residual**: per-turn
`usage` in the transcript gives the true total window size
(`input_tokens + cache_creation_input_tokens + cache_read_input_tokens`); subtract the summed
token counts of the visible chunks and the remainder is the fixed overhead. The residual is a
single lump — splitting it into "system prompt vs. tools" requires `/context` internals that
no hook exposes, so that split is out of scope. `usage` is an undocumented transcript-format
field (confirmed on a real transcript) — isolate the parser and version-guard it.

**LLM judge**
The Claude model call that receives the assembled context + [Occupancy] metrics and returns
the exhaustive [Assessment] set plus [Context health]. Also owns the holistic read that
determines what the [Current intent] _is_ (which goal is active, what it depends on).
Model choice is an implementation detail, deferred.

**Turn**
One complete assistant response cycle: user sends a message → Claude processes → Claude
finishes responding. The linter runs once per turn (after the turn completes).

**Analysis pipeline**
Four macro steps. The split between **exhaustive analysis** and **selective display** is the
load-bearing shape.

**Step 1 — Collect**
Read the [Transcript] from the most recent [Compaction boundary] forward. Split into
[Context chunk]s, compute [Chunk metrics] for each. Compute [Occupancy] mechanically
from per-turn `usage` fields (no LLM needed).

**Step 2 — Assess**
Passes the assembled context **and** the [Occupancy] metrics to the [LLM judge] in a single
call. The judge produces two things:
- Exhaustive [Assessment]s: contiguous spans that partition the context completely, each with
  polarity, impact, why, and suggested action.
- [Context health]: the whole-context verdict. Requires both span data and occupancy (e.g.
  "context is 90% full" or "too many tools loaded" cannot be derived from spans alone), so
  the judge synthesizes both signals into one holistic grade.

**Step 3 — Suggest**
Synthesizes the full assessment set (+ occupancy) into coherent corrective actions for
the user — e.g. "compact this region," "this section is irrelevant." A cluster of negative
spans becomes one recommendation, not five. **Mechanical derivation only** — rules map
assessment data to suggestions; no second LLM call. Each [Assessment] carries a
`suggested action` field that this step aggregates.

**Step 4 — Display**
Selects the notable subset of assessments + their suggestions → [Finding]s rendered to the
user. Initially: highest-impact negative assessments + standout positives. Neutral assessments
are available but rarely surfaced. Selection threshold is a deferred tuning knob.

**VS Code extension**
The delivery and display mechanism for the context linter. Users install it from the
VS Code marketplace; results are displayed in a sidebar panel. For the MVP it wires
**nothing** into Claude Code — see [Run mode]. It locates the active session transcript
itself (the path is deterministic, see [Transcript discovery]), runs the [Analysis pipeline]
on demand, and renders the result.

The sidebar panel layout (top to bottom):
1. **Command bar** — contains the "Lint context" button (targets the currently focused
   workspace). While analysis runs, shows a non-blocking spinner/progress message.
2. **Intent summary** — the judge's interpretation of the [Current intent]: what goal the
   user is actively working toward. Displayed first so the user can verify the judgment
   is calibrated before trusting the findings below.
3. **Context health** — the overall verdict (`very bad | bad | okay | good | very good`).
4. **Findings list** — the subset of [Assessment]s selected for display. For MVP: `bad`
   and `very bad` assessments only. Each finding shows:
   - the quoted text span (the verbatim excerpt from the context);
   - the rating and the why;
   - the suggestion (how to fix it) — shown below the text or on hover (TBD).

**Run mode**
How the [Analysis pipeline] is triggered. Same engine, two front doors (cf. ESLint's CLI
vs. editor integration):
- **On-demand (MVP)** — the developer triggers analysis manually (panel button / command
  palette). No Claude Code hook, no auto-config, no always-on server. Fires only when the
  developer wants to reflect on context state, sidestepping churn/blocking/cost concerns.
- **Continuous (later)** — the same engine auto-triggered by a [Stop hook] after each turn,
  plus debouncing and incremental/cached scoring to stay fast. Deferred; the real-time
  performance work lives here, not in the MVP.

**Transcript discovery**
How the MVP finds the [Transcript] without a hook to hand it the path. The location is
deterministic: `~/.claude/projects/<cwd-with-separators-as-dashes>/<session>.jsonl`
(e.g. `c:\Dev\context-monitor` → `c--Dev-context-monitor`). The extension derives the
project directory from the workspace cwd and picks the active session's `.jsonl`.

**Stop hook**
A Claude Code hook that fires automatically after each assistant turn — the auto-trigger for
the **continuous** [Run mode] only (not used by the MVP). It delivers a thin JSON payload:
`session_id`, `transcript_path`, `cwd`, `hook_event_name`, `permission_mode`, `effort.level`,
and `assistant_message` (the last response text only). The payload does **not** contain the
conversation history; `transcript_path` is the door to it. When continuous mode is built, the
hook should be a thin fire-and-forget notifier (post the path, exit 0, never block the turn)
delegating all work to the engine — and registering it raises the deferred "merge vs.
overwrite existing hooks in `~/.claude/settings.json`" question.

**Transcript**
The append-only `.jsonl` session log that `transcript_path` points to. One JSON object
per line, in arrival order: user messages, assistant messages (including `tool_use`
blocks), and tool results (file reads, command output, etc., as `tool_result` content).
This is the linter's actual data source — the hook handler reads and parses this file to
recover the context chunks. Captures nearly every chunk type; notably it does *not*
contain the system prompt, which Claude Code injects at runtime and never logs.

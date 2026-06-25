# PRD: Context Monitor — VS Code Extension MVP

## Problem Statement

Developers using Claude Code accumulate bloat in their context windows without realising it.
As a session grows, it fills with irrelevant exchanges, stale goals, redundant back-and-forth,
and structural overhead (large CLAUDE.md files, many loaded tools). The context window degrades
silently: response quality drops, token costs rise, and the developer has no visibility into
what is hurting them or what to do about it.

There is no tool that teaches a developer to build context that is effective for their current
task — small, dense with relevant information, and free of bloat. Without feedback, developers
keep repeating the same context-management mistakes session after session.

---

## Solution

A VS Code extension that acts as an ESLint for context. On demand, the developer triggers an
analysis of their active Claude Code session. The extension reads the session transcript,
passes it to an LLM judge, and renders a results panel showing:

1. The judge's interpretation of the current intent — so the developer can verify the
   judgment is calibrated before trusting the findings below.
2. A whole-context health rating — a single verdict on how well the current context serves
   the active goal.
3. A list of findings — the parts of the context that are hurting the most, each with a
   quoted excerpt, a rating, a reason, and a concrete suggestion for how to fix it.

Like ESLint, it does not block anything. It teaches. Analysis is exhaustive (every part of
the context is assessed); display is selective (only the notable problems surface as findings).

---

## User Stories

1. As a developer, I want to trigger context analysis with a single button click in the VS Code
   sidebar, so that I can get feedback without leaving my editor or interrupting my workflow.
2. As a developer, I want analysis to run in the background without blocking my editor, so that
   I can continue working while results are computed.
3. As a developer, I want to see a progress indicator while analysis is running, so that I know
   the extension is working and haven't lost my click.
4. As a developer, I want the analysis to target the Claude Code session for my currently
   focused workspace, so that I always get feedback on the right session without configuration.
5. As a developer, I want to see the judge's interpretation of my current intent at the top of
   the results, so that I can verify the judgment is based on the correct goal before trusting
   the findings.
6. As a developer, I want to correct a wrong intent interpretation by understanding what the
   judge saw, so that I can adjust my context and re-run the analysis with better framing.
7. As a developer, I want to see an overall context health rating (very bad / bad / okay /
   good / very good), so that I can get a quick signal on how healthy my session is before
   diving into details.
8. As a developer, I want context health to reflect not just individual chunk quality but also
   structural factors like window fullness and tool overhead, so that the rating captures the
   real cost picture.
9. As a developer, I want to see the specific parts of my context that are hurting it, so that
   I know exactly where to focus my cleanup effort.
10. As a developer, I want each finding to show the verbatim text from my context, so that I
    can immediately recognise which part of my session is being flagged.
11. As a developer, I want each finding to show the rating (bad / very bad) and a one-sentence
    explanation of why it is a problem, so that I understand the judgment without guessing.
12. As a developer, I want each finding to include a concrete suggestion for how to fix it, so
    that I have an actionable next step, not just a diagnosis.
13. As a developer, I want to distinguish between immediate-action suggestions ("compact this
    section now") and process suggestions ("next time, use a worktree"), so that I know which
    fixes apply to my current session and which to my future habits.
14. As a developer, I want long quoted excerpts in findings to be collapsed by default and
    expandable, so that the results panel stays readable even when findings are large.
15. As a developer, I want the findings list to be ordered by impact (worst first), so that I
    can fix the most damaging problems first without scanning the whole list.
16. As a developer, I want the analysis to start from the most recent compaction boundary, so
    that I get feedback only on the live context the model actually sees — not evicted history.
17. As a developer, I want the analysis to handle sessions that have never been compacted, so
    that the extension works from the very start of a session.
18. As a developer, I want the analysis to handle sessions that have been compacted multiple
    times, so that the extension always focuses on the current live window.
19. As a developer, I want the extension to find my active session transcript automatically,
    so that I never have to configure a path or pick a file.
20. As a developer, I want to see how full my context window is (occupancy percentage), so
    that I understand how much headroom I have before context pressure becomes critical.
21. As a developer, I want structural overhead (system prompt, tool schemas) to be accounted
    for in the occupancy display, so that the fullness figure is accurate even though those
    parts are not visible in the transcript.
22. As a developer, I want to re-run analysis after making changes to my context, so that I
    can verify an improvement and see an updated health rating.
23. As a developer, I want the extension to work without any changes to my Claude Code
    configuration, so that I can install it and use it immediately.
24. As a developer, I want the extension to never block or slow down my Claude Code turns, so
    that using the linter has zero impact on my normal workflow.
25. As a developer, I want good parts of my context to occasionally be called out (standout
    positive findings), so that I reinforce effective habits, not just fix bad ones.

---

## Implementation Decisions

### Module breakdown

**TranscriptReader**
Reads a `.jsonl` transcript file and produces typed, structured output. Responsibilities:
- Locate the most recent compaction boundary (`isCompactSummary: true` entry).
- Extract all entries from the boundary forward as `ContextChunk[]`.
- Compute `ChunkMetrics` for each chunk (token count, character length, chunk type).
- Compute `Occupancy` from per-turn `usage` fields: total tokens used, percentage of the
  model window consumed, and fixed overhead as a residual
  (`usage.input_tokens + cache_creation_input_tokens + cache_read_input_tokens` minus the
  sum of visible chunk token counts).
- Interface: `readTranscript(path: string): Promise<TranscriptResult>` where
  `TranscriptResult = { chunks: ContextChunk[], occupancy: Occupancy }`.
- This is a deep module: complex internal parsing logic, simple external interface.
  Isolated here because the transcript format is undocumented and version-sensitive — all
  format-specific knowledge is quarantined inside this module.

**LLMJudge**
Makes a single LLM API call with the assembled context and occupancy metrics. Responsibilities:
- Assemble chunks into a text representation suitable for the judge.
- Call the LLM with a structured-output prompt.
- Parse and validate the response into typed domain objects.
- Return `{ intentSummary: string, assessments: Assessment[], contextHealth: Rating }`.
- `Assessment` shape: `{ span: string, polarity: 'positive' | 'neutral' | 'negative',
  rating: Rating, why: string, suggestedAction: string }` where
  `Rating = 'very_bad' | 'bad' | 'okay' | 'good' | 'very_good'`.
- The judge's output exhaustively partitions the context: the span texts collectively
  cover the full assembled context with no gaps.
- Model choice is an implementation detail; deferred.

**SuggestionEngine**
Mechanical derivation of user-facing `Suggestion[]` from the assessment set. Responsibilities:
- Aggregate `suggestedAction` fields from negative assessments.
- Classify each suggestion as `immediate` (actionable on the current context) or
  `process` (advice for future behaviour).
- Merge adjacent or overlapping suggestions where appropriate (e.g. a run of "remove"
  suggestions across contiguous spans becomes one recommendation).
- Interface: `generateSuggestions(assessments: Assessment[]): Suggestion[]`.
- No LLM calls — purely mechanical rule application.

**AnalysisPipeline**
Thin orchestrator coordinating the four pipeline steps:
1. Collect — call TranscriptReader.
2. Assess — call LLMJudge with chunks + occupancy.
3. Suggest — call SuggestionEngine with assessments.
4. Select — filter assessments to the displayable Finding subset (bad/very bad for MVP).
- Interface: `runAnalysis(transcriptPath: string): Promise<AnalysisResult>` where
  `AnalysisResult = { intentSummary: string, contextHealth: Rating, findings: Finding[], occupancy: Occupancy }`.
- No domain logic lives here — it is glue only.

**TranscriptDiscovery**
Derives the active session transcript path from the workspace root. The path is deterministic:
`~/.claude/projects/<cwd-with-separators-as-dashes>/<session>.jsonl`.
Selects the most recently modified `.jsonl` in the project directory as the active session.

**VS Code Extension + Panel**
Registers the "Lint context" command. Manages the WebView sidebar panel lifecycle.
On command invocation: shows a progress indicator, calls AnalysisPipeline asynchronously
(non-blocking), then renders `AnalysisResult` into the panel.
Panel layout: command bar → intent summary → context health → findings list.
Each finding renders: collapsed span excerpt (expandable) + rating badge + why + suggestion(s).

### Key architectural decisions

- All domain logic (TranscriptReader, LLMJudge, SuggestionEngine, AnalysisPipeline)
  runs in plain Node.js with no dependency on the `vscode` API. The VS Code layer is a
  thin delivery shell. This keeps the engine independently testable.

- The LLM judge makes **one call** per analysis run. It receives both the assembled context
  and the occupancy metrics so it can reason across span-level and structural signals in a
  single pass. No second synthesis call.

- Assessment spans are **verbatim text excerpts** — the judge quotes the text it is
  assessing rather than returning index coordinates. No span-to-chunk mapping is needed
  for display; the user recognises the text visually. Precise in-window highlighting is
  deferred.

- Suggestion generation is **mechanical** — rule-based derivation from assessment data.
  No second LLM call. A future LLM synthesis step is possible once mechanical rules prove
  insufficient.

- The extension wires **nothing** into Claude Code for the MVP. No Stop hook, no auto-config.
  On-demand analysis only. Continuous mode (auto-trigger after each turn) is explicitly
  deferred.

---

## Testing Decisions

### What makes a good test

Tests assert observable output given a defined input — not internal implementation steps.
A test that breaks when a private function is renamed is not valuable; a test that breaks
when the pipeline returns malformed output is.

### Unit tests

**TranscriptReader**
Highest priority. The transcript format is undocumented and version-sensitive; this module
is the most likely to break silently. Tests use fixture `.jsonl` files (captured from real
sessions) and assert correct chunk extraction, boundary detection, metric computation, and
occupancy calculation. Test cases: normal session, session with no compaction, session with
multiple compactions, session with `tool_result` entries, empty session.

**SuggestionEngine**
Pure function over typed data — straightforward to test. Tests provide `Assessment[]`
fixtures and assert that the returned `Suggestion[]` has the right types, correct
immediate/process classification, and expected merging behaviour for adjacent spans.

**LLMJudge — output parser**
Test the code that validates and shapes the raw LLM API response into `Assessment[]`.
Use fixture API responses (valid, malformed, partial) and assert that valid responses
produce correctly typed output and invalid responses throw or return a typed error.
Do not test the LLM's judgments — only the parser's behaviour.

### Integration test

One end-to-end pipeline test: fixture transcript file → `AnalysisPipeline.runAnalysis()` →
assert `AnalysisResult` shape. Assertions: `intentSummary` is a non-empty string,
`contextHealth` is a valid `Rating` value, `findings` is an array, each finding has a
non-empty `span`, a valid `rating`, a non-empty `why`, and at least one `Suggestion`.
Does not assert specific LLM content — only that the pipeline produces valid, well-shaped
output end-to-end.

The LLM call is real in this test (skipped in CI when no API key is present) or stubbed
with a fixture response for deterministic local runs.

Additional fixture transcripts to add over time: post-compaction session, near-full context
window, session with large CLAUDE.md overhead.

---

## Out of Scope

- **Continuous mode**: auto-triggering analysis after each Claude Code turn via a Stop hook.
  Deferred — requires debouncing, incremental/cached scoring, and hook registration logic.
- **Precise in-window highlighting**: mapping a finding's span text back to an exact location
  in the live VS Code editor. Deferred — visual recognition of the quoted text is sufficient
  for MVP.
- **Context modification**: the extension is read-only. It does not compact, delete, or
  rewrite context on the user's behalf.
- **Multi-session analysis**: comparing context health across sessions or tracking trends
  over time.
- **Non-Claude Code transcripts**: the extension reads Claude Code `.jsonl` transcripts only.
- **Remote/SSH workspaces**: transcript discovery assumes a local filesystem path.
- **Structured factor scores** on assessments (separate numeric dimensions for relevance,
  noise, recency, etc.). The judge returns `{ rating, why }` only; additional factors are
  deferred until real transcripts surface patterns worth encoding.
- **Context health sub-signals**: whether health surfaces as one grade or multiple
  sub-signals is deferred until real data is available.

---

## Further Notes

- The transcript format (`isCompactSummary`, per-turn `usage` fields) is undocumented.
  The TranscriptReader must isolate all format-specific parsing and version-guard it
  so format changes break loudly in one place rather than silently across the codebase.
- The finding selection threshold (how bad is "bad enough" to surface) is a tuning knob,
  not a fixed value. The MVP defaults to surfacing `bad` and `very_bad` assessments only.
  This should be easy to adjust once real transcripts reveal whether the default is too
  noisy or too quiet.
- The CONTEXT.md at the project root is the authoritative domain glossary. All code
  naming should align with the terms defined there.

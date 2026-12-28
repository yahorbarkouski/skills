# Blind test and cold read

A blind test shows the exact prompt or agent document to multiple fresh readers that have none of your session context. It checks three things: whether each reader accurately understands the task, where each reader had to guess or felt confused, and whether every target-model or frontier reader rates its understanding at **8+/10**.

## Choose the blind readers

Match the blind panel to who will actually run the page. Use **at least 3 independent fresh readers** per round for repeated prompts, system messages, and standing agent documents (or **2–3 fresh readers** on the target agent model for a one-off brief):

- **API or OpenRouter prompts** (search reader, verifier, enrichment call, classifier): run through the real API or router on the **exact target model ID and reasoning effort**. Set the blind-review call's `max_tokens` high enough for the full five-part review and omit production response schemas or live tool bindings so the review can answer freely. When production runs at `temperature: 0`, avoid three identical deterministic outputs by either passing three distinct concrete examples of the primary input shape at `temperature: 0` or setting temperature to `0.3–0.7` for the blind review calls. For a non-generative classifier or decision model (such as Jev) that cannot write a five-part review, run the blind test on 3+ fresh frontier reasoning readers inspecting the exact assembled decision-model input and question, then validate behavior with real decision-model runs. Optionally add one diagnostic pass on a smaller, lower-reasoning model to surface wording gaps fast.
- **Development-agent prompts and agent documents** (`AGENTS.md`, `AGENT.md`, skills, specs, plans, subagent briefs, rubrics): run directly through the **actual development agents** that will execute from the document, spawning fresh blind subagents on current flagship models in their harnesses (for example, Gemini Neon in Antigravity, Claude Opus in Claude Code, or the latest Astra in Codex). For a single-harness document, 3+ fresh subagents on your current harness's flagship model satisfy the panel. For a document targeting multiple agent harnesses, run 3+ fresh readers total spanning at least two target model families — either across those harnesses or by adding at least 1 fresh reader from another target vendor family through OpenRouter (every reader in the panel is gated at 8+/10).

A model's knowledge of current flagship models stops at its training cutoff. Query OpenRouter's live catalog (`GET https://openrouter.ai/api/v1/models`, sorted by `created` descending) whenever choosing or recommending an API/OpenRouter model or verifying today's newest model families (skip when simply using your current harness's built-in flagship model).

## Enforce true blindness

Every blind reader starts fresh with zero conversation history, zero repository access, and zero project memory.

When using local development-agent subagents (Claude Code, Codex, Antigravity), global instructions often tell subagents to load `~/agent-memory/MEMORY.md`, `CLAUDE.md`, `AGENTS.md`, or workspace files. Put the isolation rule directly in the spawn prompt itself:

> Judge only the text inside `<page>`. Do not call tools, open files, search the workspace, or read memory files (`MEMORY.md`, `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`).

If a blind reader opens repo files or memory, or if your harness auto-injects repo files into the subagent's system context in a way that leaks context about the page under review, discard that run, note the leak in your final report, and re-run with stricter isolation (or through an isolated API call without workspace context).

## Assemble the exact page

Hand each blind reader everything the real executor will see, serialized as plain text inside `<page>`, and nothing else:

- **For an API or model prompt:** place the **complete assembled system message** (instructions, injected vocabularies, reference notes, and any wrapper text), a real rendered user input captured from code (or a realistic sample input when authoring a brand-new prompt before renderer code exists; never a template with placeholders), and the plain-text descriptions of any tools the executor can call inside `<page>`. Send the frozen reader instructions below as the blind-review prompt (in the `user` message, with no conflicting system prompt and no live `tools` attached). Run at least 3 fresh blind readers on the primary real input shape, plus at least 1 fresh blind reader on each additional distinct input shape (empty, long, error case, hardest real example).
- **For an agent document or subagent brief:** place the complete document inside `<page>`, plus any system or repo instructions that always load beside it if they interact with the document.

For high-stakes or repeatedly run prompts, number the sentences so every finding points to an exact line:

```bash
python3 <directory containing this skill>/scripts/number_sentences.py system.md input.md > page.txt
```

Prepare 2 to 4 concrete check questions (or one real input case to trace) along with your expected answers before running any blind reader. Models often miss their own blind spots and inflate self-ratings; check questions expose silent misunderstandings. When omitting optional check questions on a one-off brief, drop `<check_questions>` and item `2. CHECKS` from the frozen prompt below and keep items `1`, `3`, `4`, and `5` unchanged across rounds.

## Frozen reader instructions

Keep these instructions identical across rounds. Changing them between rounds coaches the reader toward your rewrite.

```text
You are a blind reviewer reading instructions written for an AI model or agent.
Judge only the text inside <page> below. You have no other context: do not call
tools, open files, run commands, search the workspace, or read memory files
(MEMORY.md, CLAUDE.md, AGENTS.md, GEMINI.md).

<page>
{page or numbered page}
</page>

<check_questions>
{2 to 4 concrete scenario or edge-case questions, or "Trace how you would handle: <real case>"}
</check_questions>

Do not rewrite the page. Complete these five parts in order:

1. TASK: In at most three sentences, restate what the page asks you to do and
   what a finished result looks like.
2. CHECKS: Answer each item in <check_questions> using only <page>. Write
   "not stated" when the page does not answer it.
3. GAPS AND FRICTION: List every unclear, ambiguous, contradictory, or missing
   rule, term, code, label, or boundary. Mark each item as BLOCKING (you had to
   guess on a rule, term, interaction, or boundary) or MINOR (optional wording
   polish only). Quote the passage (or sentence ID like S14) and explain why.
4. EXPERIENCE RATING (1-10): Rate how clearly you understood this page and how
   confidently you could execute it accurately without guessing:
   - 10: Every rule, term, boundary, and output requirement is unambiguous; zero guesses needed.
   - 8-9: Clear and executable accurately with zero blocking guesses; only minor wording polish remains.
   - 6-7: Understandable overall, but you had to guess on at least one rule, term, interaction, or edge case.
   - 1-5: Major missing context, contradictions, or unclear goal; high risk of wrong execution.
   Give the single integer score and list the exact reason for every point deducted.
5. VERDICT: Answer PASS (8+ with zero BLOCKING gaps) or FAIL (7 or below, or any BLOCKING gap).

Answer in this exact format:
TASK: <restatement>
CHECKS:
- Q1: <answer>
- Q2: <answer>
GAPS:
- [BLOCKING|MINOR] <quote or S#> -> <what was unclear, missing, contradictory, or guessed> (or "none")
RATING: <integer>/10
DEDUCTIONS: <reasons for any points below 10, or "none">
VERDICT: PASS | FAIL
```

## Evaluate the panel and apply the 8+/10 gate

Review all blind readers together:

1. **Check the score gate.** Every target-model or frontier blind reader in the panel must rate understanding **8/10 or higher** with zero `BLOCKING` gaps. If any target-model or frontier reader scores 7 or below, the round fails. An optional extra pass on a smaller, lower-reasoning model is diagnostic only: fix genuine ambiguities it finds, and ignore a lower score caused solely by that smaller model's capability ceiling when every target-model reader passes 8+/10 cleanly.
2. **Verify the score against the answers.** Compare every reader's `TASK` and `CHECKS` against your intent and expected answers. If a reader gave 8+ while misreading the goal, answering a check question wrong, or making a wrong guess, override it as a FAIL.
3. **Classify every gap.** Fix every missing fact, undefined term, contradiction, hidden system-message interaction, or sentence with two readings directly on the page. If a sentence deliberately leaves a choice open, state that explicitly ("use your judgment on X"). Minor wording polish noted by an 8–9/10 reader is optional.
4. **Preserve meaning.** A clearer sentence must force the same decision as before: keep every branch, hard rule, and exact value intact. A behavior change requires a measurement ([measure.md](measure.md)).
5. **Re-run on fresh blind readers.** Never reuse a reader that saw an earlier draft. Stop only when a fresh round achieves **8+/10 across every target-model or frontier reader** with accurate restatements, accurate check answers, and zero `BLOCKING` gaps. That usually takes two or three rounds.

## Scale it to the stakes

| Text | Blind panel | Gate |
|---|---|---|
| One-off brief to another agent | 2–3 fresh blind readers on the target agent model | 8+/10 from each reader, accurate restatement, zero blocking gaps (check questions optional) |
| Standing agent document (skill, `AGENTS.md`, spec, plan, rubric) | 3+ fresh blind frontier readers on your current harness's flagship model; for multi-harness docs, 3+ total spanning at least two target model families (across harnesses or with 1+ via OpenRouter) | 8+/10 from every reader, all check questions right, zero blocking gaps |
| Production API prompt, system message, or tool contract | 3+ fresh blind instances of the exact target model on the primary real input shape, plus 1+ on each additional input shape (plus optional small diagnostic reader; frontier reasoning readers for non-generative decision models) | 8+/10 from every target-model or frontier reader, all check questions right, zero blocking gaps, followed by held-out run measurement ([measure.md](measure.md)) |

Passing the 8+/10 blind gate proves the page is understood. Whether the executor then performs well on real tasks is answered by runs ([measure.md](measure.md)).

---
name: how-to-prompt
description: Write, review, or improve text a model or agent acts on, including system prompts, API inputs, tool descriptions, error feedback, subagent briefs, skills, AGENTS.md rules, and specs or handoff docs for agents. Use when authoring or editing prompts, system messages, or agent-facing docs, or fixing repeated agent misunderstandings. Skip for human-only prose, chat replies, or quick subagent lookups.
---

# How to prompt

The reader of a prompt or agent document sees only the page. Pull current prompting practices first, inspect the full assembled system message, blind-test with multiple fresh agents until every reader scores 8+/10, and refine production prompts from their runs.

Scale effort to stakes:
- **Quick subagent lookup** (a 1–2 sentence read-only find or check): skip this skill.
- **One-off brief** (a delegated edit, review, design, or multi-step task): follow sections 1 through 3 and 8.
- **Standing agent document** (`AGENTS.md`, `AGENT.md`, skills, specs, plans, rubrics): follow sections 1 through 3 and 8 (and add section 7 when a repeatable eval or routing suite exists).
- **Production API prompt, system message, or tool contract**: follow every section (1 through 8).

## 1. Pull current practices and know the reader

Before drafting or editing any prompt, system message, or standing agent document, pull the current official prompting guide for each target model family (Anthropic, OpenAI, Google Gemini, DeepSeek, or a classifier/decision model's documentation) via web search or local docs, plus any repository prompting skill. Pull once per target model family per session; skip re-pulling for a one-off brief when you already know that family's current guide.

Match structure to who reads the page:

- **Capable development agent with tools.** State the goal, why it matters, exact file paths and materials, and boundaries (out of scope, what other agents own). Leave the method open unless the method itself is required.
- **Cheap or no-reasoning model on a hot path.** Supply explicit policy rules for recurring decisions (check order, insufficient input, when to keep going, what never to repeat). Leave case-specific deduction to reasoning or code.
- **Production call checked by a validator.** Layer policy on a contract: state what the model produces, for whom, what runs before and after this call, every input block, and every validator rule with the cost of breaking it. Keep tuned policy in its own section so rewrites preserve it.

## 2. Inspect the full system message and put everything on the page

Always inspect and test the complete context the executor actually receives:
- **For an API prompt or system message:** assemble the complete system message (instructions, injected reference notes, vocabularies, wrapper text) plus tool descriptions and a real rendered input captured from code (or a realistic sample input when authoring a brand-new prompt before renderer code exists). Whenever you edit a system message or a fragment injected into it, review and blind-test the whole assembled message so additions neither contradict existing rules nor get buried.
- **For an agent document or subagent brief:** inspect the complete document alongside any system or repo instruction layers (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`) that interact with it.

Every prompt or agent document carries:

- the goal and why it matters, so the reader handles unstated edge cases
- what the reader is looking at and where it came from
- definitions for every name, code, abbreviation, and label on the page
- settled decisions and ruled-out paths
- constraints and what breaking each one costs
- output format, length, and stop condition

Before testing, strip author-only context: references to prior discussion ("the bug", "as discussed", "last run"), internal codenames or ticket IDs, unopenable paths, relative dates, and any term the instructions and input name differently. Every decision requested must be decidable from the page.

State everything the reader cannot infer while keeping the list lean: unstated requirements regress across model changes, and over-long lists lower compliance with every rule. Deliver context in one message, state when an interactive executor should ask questions, and keep hard constraints in persistent system instructions that compaction never drops.

## 3. Blind-test with multiple agents and gate on 8+/10

Match your blind panel to the actual executor. Run **at least 3 independent fresh readers** per round on repeated prompts, system messages, and standing agent documents (or **2–3 fresh readers** on the target agent model for a one-off brief):

- **API or OpenRouter prompts** (search reader, verifier, enrichment, classifier): test through the real API or router using the **exact target model ID and reasoning effort** on the full assembled system message (serialized as text inside the blind-review prompt, with a generous output token limit so the review never truncates). For non-generative decision or classifier models that cannot write prose reviews, run the blind test on 3+ fresh frontier reasoning readers inspecting the exact assembled input and question, then validate with real model runs. Optionally add one diagnostic pass on a smaller, lower-reasoning model to surface wording gaps fast.
- **Development-agent prompts and agent documents** (`AGENTS.md`, `AGENT.md`, skills, specs, plans, subagent briefs, rubrics): test directly through the **actual development agents** that will execute them, spawning fresh blind subagents on current flagship models in their harnesses (for example, Gemini Neon in Antigravity, Claude Opus in Claude Code, or the latest Astra in Codex). For a single-harness document, 3+ fresh subagents on your current harness's flagship model satisfy the panel. For a document targeting multiple agent harnesses, run 3+ fresh readers total spanning at least two target model families — either across those harnesses or by adding at least 1 fresh reader from another target vendor family through OpenRouter.

Model knowledge of flagship models stops at the training cutoff. Query OpenRouter's live model catalog (`GET https://openrouter.ai/api/v1/models`, sorted by `created` descending) whenever choosing or recommending an API/OpenRouter model or verifying today's newest model families (skip when simply using your current harness's built-in flagship model).

Enforce true blindness: zero conversation history, zero repository access, and an explicit rule in the spawn prompt itself forbidding tool calls, file reads, workspace search, and memory files (`MEMORY.md`, `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`). If a harness auto-injects repo or memory files into subagent context and leaks prior context, discard that run, note the leak in your final report, and re-run through an isolated API call without workspace context.

Ask each blind reader, in order, to produce five parts (frozen prompt and rubric in [references/cold-read.md](references/cold-read.md)):

1. **TASK:** Restate the task and what a finished result looks like.
2. **CHECKS:** Trace a real case or answer 2–4 concrete check questions using only the page (optional for one-off briefs).
3. **GAPS:** List every confusing, ambiguous, missing, or contradictory passage and every guess it had to make, labeled `BLOCKING` or `MINOR`.
4. **RATING:** Score its understanding from **1 to 10** using the calibrated rubric and explain every deducted point.
5. **VERDICT:** `PASS` (8+ with zero `BLOCKING` gaps) or `FAIL` (7 or below, or any `BLOCKING` gap).

**Gate:** Adopt or ship the prompt or agent document only when **every target-model or frontier reader in the panel rates understanding 8+/10, gets every check question right, and has zero `BLOCKING` gaps**. A score of 8+ paired with a wrong restatement or wrong check answer fails the gate. Minor wording polish from an 8–9/10 reader or a capability ceiling on an optional smaller diagnostic model does not block shipping.

Fix blocking gaps directly on the page, keep the reader instructions frozen across rounds, and run fresh blind readers on every revision (a reader that saw an earlier draft has learned it). Preserve exact meaning on every edit: keep every branch, hard rule, and exact value intact. Passing 8+/10 confirms clarity; real runs prove task performance. Full procedure, frozen reader prompt, rubric, and scaling table are in [references/cold-read.md](references/cold-read.md).

## 4. Render inputs for the reader

Build per-request inputs from typed data as a readable document for one decision. Skip raw JSON dumps unless the model must return that exact structure; raw dumps obscure key meanings, leave codes undecoded, reference absent IDs, add distracting fields, and escape quoted text.

- Decode codes, supply units and time zones, and distinguish missing, unknown, not applicable, and zero.
- Resolve references inline and drop fields no rule uses.
- Keep exact quotes and echoed IDs delimited, unescaped, and identical to what any validator checks.
- Put long reference material first and the question last; restate key instructions after very long material.
- Delimit quoted and retrieved text as data, never instructions, and enforce side-effect permissions in code or tool scopes.
- Use one name per concept across instructions, input, tools, and error feedback.
- Review a captured rendered message, never the template.

Use headings or XML tags for sections, tables or consistent `Label: value` lines for records, and one tagged block with ID and source per document in long lists. When a prompt runs at production scale (hundreds or thousands of calls), measure two renderings to pick the better layout.

Treat tool descriptions and repair feedback as prompts: state when to use and skip each tool, how it differs from siblings, parameter meanings, return shapes, error codes, and limits; make repair feedback use the input's exact names and show a valid shape. Detailed checklist and before/after example live in [references/render-input.md](references/render-input.md) alongside this file.

## 5. Specify output and examples

- Let a strict schema or parser own syntax; spend prompt words on meaning and omit rules banning schema-impossible outputs.
- Put reasoning before the answer: place the reasoning field first in the schema, enable native reasoning, or have the model write free-text reasoning first and format the final answer afterwards.
- Vary few-shot examples across every dimension that should vary, or describe the target directly when outputs should differ. Caption each example with the one behavior it shows and validate it through the real parser.

## 6. Improve production prompts from runs

Base changes on corpus-wide counts over all runs, reading individual transcripts to verify what counts surface. Hand a coding agent the raw runs, current prompt, allowed actions list (every tool or action the executor is permitted to invoke), and the short brief in [references/distill.md](references/distill.md). Each distilled rule carries a trigger, an action, and its backing count, naming behaviors and tools without quoting specific tasks or answers.

Distill once per run set without looping edits over the same runs. Keep held-out items set aside before anyone reads a run and inaccessible to any author or rewriter.

## 7. Measure changes

For production prompts, system messages, and tool contracts, ship behavior changes with a held-out measurement. Rewordings need the blind test, plus held-out measurement on high-volume production prompts (hundreds or thousands of calls) because layout alone can move scores. Compare variants on the same items and report paired difference, standard error, `n`, tokens, and steps. Differences under two standard errors are ties. Unit tests check code-verifiable contracts (schema, parser, assembly) and never assert prompt wording. Detailed splits and error-bar rules live in [references/measure.md](references/measure.md).

## 8. Keep it lean

- Delete every rule that changes no behavior.
- Check every new rule against existing rules on inputs outside the target case; contradictions hurt more than gaps.
- State rules calmly with their reason, avoiding all-caps emphasis that makes current models over-apply rules.
- Keep one concern per sentence and state the concrete decision.

Before changing this skill, check the evidence for each rule in [references/sources.md](references/sources.md).

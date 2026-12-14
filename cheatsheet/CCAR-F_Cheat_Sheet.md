# 01 · Exam strategy
> Domains: exam overview · Tasks: —

## Exam format and how it is scored {MED} [exam]
**What it is:** A 60-item, scenario-based exam. Each sitting draws 4 scenarios at random from a published bank of 6, and items are written against the guide's 30 task statements.
**Used for:** Planning your time and knowing which scenarios and domains to drill.

#### Key facts
- `60` items, `120` minutes. That is about 2 minutes per item, and stems are long.
- `4` of `6` scenarios appear: Customer Support Resolution Agent, Code Generation with Claude Code, Multi-Agent Research System, Developer Productivity with Claude, Claude Code for CI, Structured Data Extraction.
- Pass mark is a scaled `720` on a `100–1,000` scale. The exam is criterion-referenced, so you are measured against a fixed standard, not against other candidates.
- The score report shows pass/fail, the scaled score and percent correct per domain. Domain percentages do not decide the pass.
- Weights are D1 `27%`, D2 `18%`, D3 `20%`, D4 `20%`, D5 `15%`. A weight is the share of scored items, not a measure of difficulty.
- Item types are single-choice and multiple-response. Each item states how many answers to select.

#### Exam catches
- A weight is not difficulty: D5 is only 15% but runs through three scenarios (support, research, extraction).
- Scenario stems repeat details across items. Re-read the scenario's constraint (e.g. "80%+ first-contact resolution") before each item.

#### Remember
60 items, 120 min, 4 of 6 scenarios, 720 to pass.

## Prompt vs code: the architect's core split {HIGH} [exam]
**What it is:** The central architect decision. Some rules stay at Claude's discretion (prompts, examples); others your code enforces (hooks, gates, validation).
**Used for:** Ruling out half the options on any item that asks how to make a behaviour reliable.

#### Key facts
- A rule in the prompt is probabilistic: it holds on most runs, and a non-zero share skip it however clearly it is written (guide 1.4).
- A rule in code is deterministic: a check that runs before the operation holds on every run, including runs nobody reviews.
- Leave to the model: which valid path fits, how to word a reply, what to inspect next in unusual cases, when a soft rule should bend.
- Enforce in code: the required order of two operations, an approval threshold, the permission an operation needs, and the record that must exist before work counts as done.
- The deciding test is the cost of a failure (money, law, safety), not how clear the wording is.
- The canonical example is guide sample Q1: the agent skipped `get_customer` in `12%` of cases. Fix: a programmatic prerequisite that blocks `lookup_order` and `process_refund` until a verified customer ID exists.
- Every host (Claude Code, Agent SDK, your own loop) drives the same agentic loop over stateless API calls. MCP supplies tools to all of them.

#### Exam catches
- "Make the instruction MANDATORY / move it to the top / add few-shot examples" only raises the compliance rate; it never makes it 100%.
- A routing classifier that limits which tools are available fixes availability, not ordering (Q1 option D).
- The opposite error also appears: building infrastructure (classifier, router) when the problem is a missing description or criterion. Code is for rules that must hold; prompts are for judgement.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Agent sometimes skips a required step before a financial action | Programmatic prerequisite or hook that blocks the later call | Stronger system prompt; few-shot examples; routing classifier |
| A rule's failure would be costly or illegal | Enforce in code outside model discretion | Rewording, capitals, repeating the rule |
| A behaviour needs judgement (tone, which path) | Prompt guidance, criteria, examples | Hard-coded decision trees |

#### Remember
If skipping it costs money, breaks a law or hurts someone, it goes in code.

## Using the blueprint and answering multiple-response items {MED} [exam]
**What it is:** How to turn the guide's domains, task statements and sample questions into a study plan and an answering habit.
**Used for:** Allocating revision time and avoiding avoidable mistakes on "select N" items.

#### Key facts
- The hierarchy is guide → 5 domains → 30 task statements → knowledge and skills bullets. Every item maps to one of these bullets.
- By weight: D1 (loops, subagents, sessions) first, then D3 and D4 (config, skills, plan mode, CI; criteria, few-shot, schemas, batches), then D2 (descriptions, errors, MCP), then D5 (escalation, recovery, provenance).
- For multiple-response items, select exactly the number stated. There is no partial credit to chase by picking extra.
- Use the per-domain percentages from a practice exam to target revision.

#### Exam catches
- Picking one extra "also true" option on a select-2 item turns a right answer wrong.
- The 12 official sample questions show the distractor patterns the real items reuse: over-engineering, prompt-only enforcement, wrong component blamed, non-existent flags.

#### Remember
Study by weight; select exactly N.

## Reading a stem {HIGH} [exam]
**What it is:** Most stems have a setting, a symptom, a constraint, an ask and an instruction. Find the root cause the symptom points to, then the option that removes it.
**Used for:** Every item.

#### Key facts
- Setting: what is under test. Symptom: what fails, and why existing checks miss it. Constraint: which failure is tolerable (cost, latency, "first step"). Ask: "most effective" means one change that removes the cause. Instruction: select exactly N.
- Worked example (extraction): the schema requires a batch number per line, but some lines have none, so the audit finds well-formed invented numbers.
- Answer: make the field nullable and describe null as correct. Wrong: a "never invent" prompt (schema still demands a value); a retry against supplier records (each retry is another guess); a bigger model with extended thinking (nothing points to capacity).
- Test each option against the stem's evidence; reject options that fix a different problem.

#### Exam catches
- "First step" favours the cheapest root-cause fix; "must always" favours code enforcement. Read which one the stem asks.

## Where a fix can sit {HIGH} [exam]
**What it is:** A ladder of fix locations, from inner (cheap, usually followed) to outer (costly, always holds): instruction → examples → interface (tool names, descriptions, schemas) → architecture → code outside the model.
**Used for:** Choosing proportionate fixes.

#### Key facts
- Pick the innermost layer that actually addresses the cause. Thin description → interface. Inconsistent format → examples. Must-always rule → code.
- Over-engineering (classifiers, routers, new models) loses when a prompt, description or schema fix has not been tried.
- Under-engineering (prompt wording) loses when failure has financial, legal or safety consequences.

#### Exam catches
- Jumping to the outermost layer (new model, classifier) for an interface problem, or staying at the instruction layer for a must-hold rule.

#### Remember
Smallest fix that removes the cause, unless it must hold every time.

## Final-week checklist and pacing {MED} [exam]
**What it is:** A short readiness routine built from the domain checklists.
**Used for:** The last days before the exam.

#### Key facts
- Re-read guide sections 6 and 9 and this sheet's decision rules. Re-do the 12 sample questions, explaining why each wrong option loses.
- Take a timed practice exam and revise the weakest domains it reveals.
- Pace: about 2 minutes per item. Flag long items and return to them.

#### Exam catches
- Memorising product trivia (hook timeouts, permission-mode internals) over the guide's decision patterns; LLM-generated practice items skew toward trivia.

# 02 · Agentic Architecture & Orchestration (27%)
> Domains: D1 · Tasks: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 2.3, 4.3, 4.6, 5.1, 5.6

## Content blocks and stop_reason {HIGH} [1.1]
**What it is:** A response is a list of typed content blocks (`text`, `tool_use`, `thinking`) plus a `stop_reason` that says why generation stopped.
**Used for:** Deciding the next step in any loop, which the exam tests directly (1.1).

#### Key facts
- `response.content` is a list. Branch on each block's `type`, never on its position. `content[0].text` breaks once tools or thinking are on.
- A `tool_use` block carries `id`, `name` and `input` for one call. A `thinking` block appears only when thinking is enabled.
- `stop_reason` values the exam uses: `"tool_use"` (not done: run the tool and call again) and `"end_turn"` (complete: present the answer).
- Others to recognise: `"max_tokens"` (truncated, never treat it as final), `"stop_sequence"` (hit one of your strings), plus `pause_turn` and `refusal`.
- One response can contain text and a pending tool call together. Text being present is not a completion signal.

#### Exam catches
- "Check whether the response contains text" as the done test is a named anti-pattern (1.1).
- "Check whether the text ends in a full sentence" cannot detect truncation; only `stop_reason == "max_tokens"` can.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Loop exits while Claude still wanted a tool | Continue while `stop_reason == "tool_use"` | Stop when text appears |
| Answer looks complete but may be cut | Check `stop_reason` for `max_tokens`; raise the cap and resend | Judge by punctuation |
| Parser crashes when thinking is on | Iterate blocks by `type` | Read `content[0]` |

#### Snippet
```python
for b in response.content:
    if b.type == "text":       show(b.text)
    elif b.type == "tool_use": queue(b.id, b.name, b.input)
if response.stop_reason == "max_tokens": retry_with_more_room()
```

#### Remember
Read `stop_reason` first, then each block by type.

## Request controls: max_tokens, system and tool_choice {MED} [1.1, 4.3, 2.3]
**What it is:** The request fields that shape output: `max_tokens` (a hard cap), `system`, `tools` and `tool_choice`, `stop_sequences` and sampling settings.
**Used for:** Recognising which knob controls what, and which knobs are distractors.

#### Key facts
- `max_tokens` is required and only stops runaway generation. Claude does not aim for it, and raising it does not change how Claude answers. Thinking tokens count against it.
- On a `max_tokens` stop: raise the cap and resend, or ask for less. Never store or show the output as final.
- `tool_choice` has three exam values: `{"type": "auto"}` (default when tools are present; text allowed), `{"type": "any"}` (must call some tool), `{"type": "tool", "name": "..."}` (must call that tool). Full rules are in section 03.
- `stop_sequences` halt generation on your own strings. `temperature`: low for extraction and code, higher for brainstorming.
- Look up current model IDs in the published model list; don't rely on memorised ones.

#### Exam catches
- Streaming, rate limits, token counting and pricing calculations are out of scope. Options that hinge on them are usually distractors.
- `max_tokens` is not a length instruction. "Set max_tokens lower to get shorter answers" truncates instead.

#### Heads-up
- Some sources also show `thinking={"type": "adaptive"}` and `output_config.effort`. These are product details the guide does not test.

## Claude decides, your code executes {MED} [1.1]
**What it is:** Claude only emits tokens. A tool call is a request: Claude picks the tool and writes the arguments, and your code runs it and returns the result.
**Used for:** Locating where a failure lives: in model choice (descriptions, prompts) or in your executor (dispatch, appending, errors).

#### Key facts
- Write a tool for each thing Claude cannot do reliably: read a clock (`get_current_datetime`), do long date arithmetic (`add_duration_to_datetime`), take an action (`set_reminder`).
- Four pieces with the raw API: the tool function (validates and raises on bad input), the schema Claude reads, a dispatcher mapping `name` to function, and the loop that resends history.
- An agent is Claude (reasons) + tools (act) + loop (carries each result forward). Remove one and it is no longer agentic.
- The Agent SDK and Claude Code run the loop for you; the request → execute → return cycle is the same.
- Guide 1.1 distinction: model-driven decision-making (Claude picks the next tool from context) vs pre-configured decision trees or fixed tool sequences.

#### Exam catches
- Scripting a fixed tool sequence "for reliability" removes the model's ability to adapt to cases you didn't enumerate. Enforce only the order that must hold (gates), and let Claude choose the rest.

#### Remember
Claude requests; code executes; the loop carries the result back.

## Loop mechanics: appending tool results {HIGH} [1.1]
**What it is:** The exact sequence that keeps the loop going: append Claude's whole turn, run every requested tool, return one `tool_result` per call in a single user message, and resend with the same `tools`.
**Used for:** Implementing 1.1 and debugging loops where results are lost.

#### Key facts
- Append the assistant `content` unchanged (every block, not just the text) as an `assistant` message.
- Then add one `user` message holding one `tool_result` per `tool_use` block, failures included: `{"type": "tool_result", "tool_use_id": <call id>, "content": "<string>", "is_error": false}`.
- There is no tool role. Calls arrive in assistant messages and results go back in user messages.
- `tool_use_id` must equal the call's `id`. Encode dicts, lists and numbers as JSON strings.
- `tool_result` blocks come first in that user message. Don't add trailing text like "Here's the result"; it can cause empty `end_turn` replies.
- Resend the tool definitions on every follow-up, even when no further call is expected.
- Appending results lets the model reason about its next action with the new information (guide 1.1).

#### Exam catches
- Appending only a summary of the result or only the text block means Claude repeats calls or reasons blind.
- A missing `tool_result` for a kept `tool_use` id makes the API reject the next request (a hard failure).

#### Snippet
```python
while True:
    r = client.messages.create(model=M, max_tokens=4096, tools=TOOLS, messages=msgs)
    msgs.append({"role": "assistant", "content": r.content})
    if r.stop_reason != "tool_use":
        break                                   # end_turn: present the answer
    results = [{"type": "tool_result", "tool_use_id": b.id, "content": run(b)}
               for b in r.content if b.type == "tool_use"]
    msgs.append({"role": "user", "content": results})
```

#### Remember
Whole turn in, one result per call out, same user message, same tools.

## Loop termination: stop_reason, not text or caps {HIGH} [1.1]
**What it is:** The only correct primary stop signal is `stop_reason`: continue on `"tool_use"`, stop on `"end_turn"`.
**Used for:** The three named anti-patterns in guide 1.1, which appear as distractors.

#### Key facts
- You loop rather than count because you cannot predict how many calls a question needs.
- A question needing no tool exits after one request with no special case.
- The guide's anti-patterns are: (1) parsing natural language ("I'm done", "TASK COMPLETE") to end the loop; (2) an arbitrary iteration cap as the primary stop; (3) treating "assistant returned text" as completion.
- A cap (`max_turns`, `--max-turns`) is fine as an outer safety net for runaway loops. The loop still exits on `stop_reason`.
- If code tests `!= "tool_use"`, a `max_tokens` stop also exits. That output is truncated, not finished.

#### Exam catches
- "Tasks get cut off at iteration 5, so raise the cap or tune it per task type" is wrong: terminate on `stop_reason` and keep the cap only as a generous guardrail.
- "Prompt Claude to say DONE when finished" is text parsing under another name.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Loop stops early because the response contained text | Branch on `stop_reason` | Keyword-match "done"; check for text |
| Long tasks truncated at a fixed iteration count | End on `end_turn`; cap only as a safety net | Raise or tune the cap |
| Runaway loop risk in production | Keep a generous `max_turns` guardrail plus a `stop_reason` exit | Remove all limits; use the cap as the main logic |

#### Remember
`stop_reason` ends the loop; a cap only catches runaways.

## Parallel and dependent calls {MED} [1.1, 1.3]
**What it is:** Independent tool calls can share one assistant turn; a call that needs an earlier result waits for the next turn.
**Used for:** Latency questions, and the API basis for emitting several Task calls at once (1.3).

#### Key facts
- Independent calls: one assistant message with several `tool_use` blocks (ids A, B, C), then one user message with results for A, B and C.
- Dependent calls take a turn each: `get_current_datetime`, then `add_duration_to_datetime` (needs turn 1), then `set_reminder` (needs turn 2).
- The same mechanism spawns parallel subagents: several Task calls in one coordinator response (section 07).
- The Agent SDK runs read-only tools concurrently and state-changing ones (Edit, Write, Bash) sequentially.

#### Exam catches
- Returning results for parallel calls in separate user messages breaks the one-result-message rule.

## The tool ran, but Claude never saw the result {MED} [1.1]
**What it is:** A plumbing bug in your loop: the tool executed, but no `tool_result` went back into `messages`.
**Used for:** Debugging items where logs show the call succeeded and Claude repeats it or answers without the data.

#### Key facts
- A log line, a return value or a local variable is not context. Only what goes back into `messages` reaches Claude.
- If the call stays in history without a result → hard failure (the API rejects the next request). If the call is dropped → silent failure (Claude decides again, blind).
- Check in order: one `tool_result` per call ID, all in the same user message; the whole assistant turn appended; content sent as text with dicts and lists JSON-encoded.

#### Exam catches
- Re-prompting Claude to "use the tool output" can't fix a result that was never sent. Read the message list your code actually sent.

## The SDK runs the loop: query, options, results {MED} [1.1]
**What it is:** The Agent SDK is Claude Code's engine as a Python or TypeScript library. It runs the agentic loop, built-in tools, permissions, hooks and sessions for you, configured by one `ClaudeAgentOptions`.
**Used for:** Choosing the SDK over hand-writing a loop, and reading run outcomes correctly.

#### Key facts
- Client SDK (raw API): you build the loop, tools, gates and sessions. Agent SDK: `query(prompt, options)` streams typed messages. Claude Code: the same engine in the terminal or headless.
- Message stream: `SystemMessage` (init) → `AssistantMessage` (text and `ToolUseBlock`s) → `UserMessage` (`ToolResultBlock`s) → one final `ResultMessage`.
- Options read once: `system_prompt`, `agents`, `mcp_servers`, `setting_sources`. Applied at every call: `allowed_tools`, `permission_mode`, `hooks`.
- `ResultMessage.subtype`: `success`, `error_max_turns`, `error_max_budget_usd`, `error_during_execution`, `error_max_structured_output_retries`. Only `success` has a `result`; all carry `session_id`.
- `max_turns` is a safety cap with no default. A capped run has no answer, so branch on `subtype`.

#### Exam catches
- Rebuilding the loop, tools and permissions on the raw API when the app needs built-in tools is wasted effort; use the Agent SDK.

#### Remember
One options object per run; branch on `ResultMessage.subtype`.

## Hub-and-spoke: the coordinator owns routing {HIGH} [1.2]
**What it is:** A coordinator manages all communication between subagents, plus error handling and information routing. Subagents talk only to the coordinator.
**Used for:** Scenario 3 (multi-agent research) architecture items.

#### Key facts
- Coordinator duties: decompose the task, choose which subagents are needed, delegate with complete briefs, aggregate and validate, handle errors and retries, answer the user.
- Subagents have no channel to each other, no view of the coordinator's conversation, and no reply to the user (only a final message to the coordinator).
- Why the hub (guide 1.2): observability (one trace), consistent error handling (one retry and fallback policy), controlled information flow (one subagent's long exploration stays out of the other windows).
- Give each subagent a bounded role, only its role's tools, and an output contract. Fix the fields its final message must carry before delegating, because only that message returns.
- Engineering post: the lead agent plans and spawns 3–5 subagents in parallel. Multi-agent is a poor fit when agents need heavily shared context.

#### Exam catches
- A subagent passing results or instructions directly to another subagent bypasses the coordinator and loses observability.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Subagent B needs subagent A's findings | Coordinator puts them into B's prompt | Direct A-to-B channel; shared memory |
| Errors handled differently in each agent | Route through the coordinator for one policy | Per-agent ad hoc handling |

#### Remember
Every edge ends at the coordinator.

## Dynamic selection and narrow decomposition {HIGH} [1.2]
**What it is:** The coordinator picks which subagents to run based on query complexity, and its decomposition must cover the whole topic. A too-narrow split produces confident, incomplete reports.
**Used for:** Guide sample Q7 and the "always run the full pipeline" anti-pattern.

#### Key facts
- One fact → search alone. A broad topic → search → analysis → synthesis → report. Unneeded subagents still cost full runs and add latency.
- Q7: "impact of AI on creative industries" was decomposed into digital art, graphic design and photography. Every subagent succeeded, yet music, writing and film were missing.
- Q7 root cause: the coordinator's task decomposition is too narrow (guide 1.2 risk).
- Engineering guidance: scale effort to complexity (simple fact-finding = 1 agent; comparisons = 2–4; complex research = 10+).

#### Exam catches
- Q7 wrong options blame downstream agents that worked correctly within their assigned scope: synthesis gap detection, broader search queries, analysis relevance filters.
- A failed source returns an error; an unassigned topic returns nothing at all, and nothing gets logged.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| All subagents succeed but whole subdomains are missing; logs show narrow subtasks | Fix the coordinator's decomposition | Retune search, analysis or synthesis |
| Simple factual query runs the full pipeline | Coordinator selects subagents by complexity | Always run every subagent |

#### Remember
Read the coordinator's log first; blame the assignment, not the worker.

## Goals and quality criteria; iterative refinement {HIGH} [1.2, 1.3]
**What it is:** Prompt the coordinator (and subagents) with goals and quality criteria, not step-by-step call lists, and loop until coverage is sufficient.
**Used for:** Guide 1.3 (goals over procedures) and 1.2 (refinement loops).

#### Key facts
- Coordinator prompt: GOAL; QUALITY CRITERIA (no major area uncovered, every claim sourced and dated, conflicting findings both reported); DONE WHEN the criteria hold, not after N rounds.
- Refinement loop (guide 1.2): evaluate the synthesis output for gaps → re-delegate targeted queries to search and analysis → re-run synthesis → stop when coverage is sufficient.
- Use targeted queries for the named gaps, not the original brief again.
- Goals let subagents adapt when results differ from expectations; procedural instructions are brittle.
- Each delegation should state the objective, output format, tool and source guidance, and task boundaries.

#### Exam catches
- A fixed call list runs in order, and nothing measures whether the report is any good.

#### Remember
Tell agents what good looks like, not which buttons to press.

## Subagents: AgentDefinition and the Task tool {HIGH} [1.3, 1.2]
**What it is:** Subagents are defined with `AgentDefinition` in the coordinator's `agents` option and spawned when the coordinator calls the Task tool.
**Used for:** Guide 1.3's configuration items, especially "nothing spawns".

#### Key facts
- `AgentDefinition(description, prompt, tools, model)`. Only `description` and `prompt` are required. The name is the key in the `agents` dict.
- `description` tells the coordinator when to use the subagent, so include a trigger ("Use after any change to auth code").
- `prompt` is the subagent's system prompt: role, method, answer format.
- `tools` restricts the subagent's tool set; omitted means it inherits everything.
- Guide 1.3: the coordinator's `allowedTools` must include `"Task"`, or no subagent can be spawned.
- The coordinator calls Task with `subagent_type` and `prompt`. The subagent starts fresh, receives only that prompt, and returns only its final message. Its intermediate tool calls stay out of the main conversation.
- Programmatic definitions override same-named files in `.claude/agents/`.

#### Exam catches
- A perfect `AgentDefinition` with `allowed_tools=["Read"]` spawns nothing; add `"Task"`.
- `AgentDefinition(name=..., system_prompt=..., allowed_tools=...)` is not a real form.

#### Snippet
```python
reviewer = AgentDefinition(
    description="Reviews code for security flaws. Use after changes to auth code.",
    prompt="You are a security reviewer. Report file, line, issue, fix.",
    tools=["Read", "Grep", "Glob"])
options = ClaudeAgentOptions(agents={"security-reviewer": reviewer},
                             allowed_tools=["Read", "Grep", "Glob", "Task"])
```

#### Remember
No "Task" in allowedTools, no subagents.

#### Heads-up
- Current SDK docs call the spawning tool `Agent` (renamed from Task, which is still accepted). The guide says Task: answer Task.

## Context passing: subagents inherit nothing {HIGH} [1.3, 5.6]
**What it is:** A subagent sees only its own system prompt, its tool definitions, and the Task prompt string. All needed findings must be written into that prompt, as structured data that keeps source metadata.
**Used for:** Guide 1.3 skills on passing prior findings and preserving attribution.

#### Key facts
- Crosses into a subagent: the Task prompt, its own `prompt` and tools, and project CLAUDE.md (configuration via `setting_sources`).
- Does not cross: the coordinator's history, the coordinator's tool results, or findings from earlier invocations. Two calls to the same subagent type share nothing.
- Failure example: synthesis told to use "the search results above" when no "above" exists in its window. The call succeeds silently, so the gap is easy to miss.
- Include complete findings from prior agents directly in the prompt (e.g. web search results and document analysis outputs for synthesis), plus file paths, error messages, decisions, and restated must-hold rules.
- Separate content from metadata (guide 1.3): `claim`, `evidence_excerpt`, `source_name` or URL, `source_location` (page), `publication_date`, `method`, `relevance`. The claim can be reworded later; the metadata is copied unchanged.
- Upstream agents should return structured facts, citations and relevance scores, not reasoning chains (guide 5.1).

#### Exam catches
- "Enable shared memory between agents" or "rely on automatic inheritance" describe mechanisms that don't exist.
- Summarising findings before handoff and dropping URLs or page numbers loses attribution.
- Giving synthesis the search tools so it can find things again over-provisions it.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Synthesis report lacks details or citations found earlier | Pass full structured findings with metadata in its Task prompt | Shared memory; give it search tools |
| Downstream agent has a tight context budget | Change the upstream output to structured key facts | Add a summarising middle agent |

#### Snippet
```python
findings = [{"claim": "About a third of teams use it.",
             "evidence_excerpt": "roughly one in three",
             "source_name": "Platform adoption survey",
             "source_location": "p. 12", "publication_date": "2026-03"}]
prompt = f"Write the market section.\nFINDINGS:\n{json.dumps(findings)}\nKeep every source."
```

#### Remember
If it isn't in the Task prompt, the subagent doesn't know it.

## Parallel spawning and scope partitioning {HIGH} [1.3, 1.2]
**What it is:** Emit every independent Task call in a single coordinator response, and give each subagent a distinct, bounded slice so work is neither duplicated nor missed.
**Used for:** Latency items and duplicate-findings items.

#### Key facts
- All Task calls in one assistant message → the wait equals the slowest run. One per turn → the sum of runs plus a round trip each (guide 1.3).
- The same `subagent_type` with 3 briefs is 3 separate runs.
- A brief can share the response only if it can be written in full now. A brief that needs earlier findings waits a turn.
- Partition by distinct subtopics or source types (guide 1.2): list the whole topic, divide it, state the boundaries in each brief, and label findings by slice so duplicates show.
- Overlap example: "music and audio" and "music production" briefs both found the same tools, while writing and film were never assigned.

#### Exam catches
- Deduplicating in synthesis treats the symptom; fix the partition in the briefs.
- Spawning parallel subagents one per turn is a named trap.

#### Remember
Independent briefs: one response, distinct slices.

## Hooks as deterministic control {HIGH} [1.4, 1.5]
**What it is:** Hooks give deterministic guarantees; prompt instructions give probabilistic compliance. When a business rule must always hold, it goes in a hook.
**Used for:** The single most reused decision pattern on the exam (guide 1.4, 1.5, Q1).

#### Key facts
- Q1 data: a verify-before-refund instruction was still skipped in 12% of production cases. Clearer wording and few-shot examples reduce skips but never eliminate them.
- Flow: `tool_use` → `PreToolUse` decides. Allow → the tool runs, then `PostToolUse` sees the result before Claude does. Deny → the call never runs, and the denial reason returns as the tool result.
- Per turn: `UserPromptSubmit` once (add context), `PreToolUse` per call (deny or rewrite), `PostToolUse` per call (rewrite the result), `Stop` once (refuse the end).
- Hooks run before permission rules and modes. A hook deny holds even under `bypassPermissions`.
- Trade-offs: a hook can't judge legitimate exceptions, and it is code to maintain. Tone and format preferences stay in the prompt.

#### Exam catches
- "Use a stronger system prompt", "add few-shot examples" and "move the rule to the top" all remain probabilistic.
- A hook matcher must use the full MCP tool name, e.g. `"mcp__support__.*"`.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Business rule requires guaranteed compliance | Hook (PreToolUse gate) | Prompt emphasis; few-shot |
| Behaviour is a style or tone preference | Prompt instruction | Hook |

#### Remember
Must always hold → hook. Should usually hold → prompt.

## Value gates and sequence gates {HIGH} [1.4, 1.5]
**What it is:** `PreToolUse` denials of two kinds. A value gate checks the arguments (a refund over a limit). A sequence gate checks what has already run (no refund before verification). The denial reason names the next step.
**Used for:** Guide 1.4's "block process_refund until get_customer returned a verified ID" and 1.5's "block refunds above $500 and redirect to escalation".

#### Key facts
- Value gate: a `process_refund` call with an amount over `REFUND_LIMIT` (the guide uses $500) is denied before it runs, so no money moves. The reason tells Claude to call `escalate_to_human` with the customer ID, root cause and amount.
- Sequence gate: a `PostToolUse` hook stores `customer_id` when `get_customer` returns. A `PreToolUse` hook denies `lookup_order` and `process_refund` until that ID exists.
- Trace: early refund denied → Claude calls `get_customer` → retried refund runs. The gate blocks and teaches.
- Hook decisions: `allow`, `deny` (the reason replaces the result), `ask`, `updatedInput` (replaces the whole input, so include every field), `{}` (no decision).
- A bare denial with no reason leaves the agent stuck. Always name the missing step.

#### Exam catches
- Restricting the tool set does not enforce sequence; availability is not ordering.
- Post-hoc audits catch violations after the money has moved.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Refunds above $500 must go to a human | PreToolUse deny over the threshold, reason redirects to escalation | System-prompt rule; post-hoc audit |
| Step A must precede B on every run | Deny B until A has returned | Tool restriction; forced tool_choice |
| Agent stalls after a block | Deny reason names the next call | Silent deny |

#### Snippet
```python
GATED = {"mcp__support__lookup_order", "mcp__support__process_refund"}
async def require_id(input_data, tool_use_id, context):          # PreToolUse
    if input_data["tool_name"] in GATED and not state["customer_id"]:
        return deny("Verify the customer with get_customer first.")
    if input_data["tool_input"].get("amount", 0) > 500:
        return deny("Over $500: call escalate_to_human with ID, cause, amount.")
    return {}
```

#### Remember
Value gate checks the arguments; sequence gate checks the history.

## Structured handoff to a human {HIGH} [1.4]
**What it is:** When escalating mid-process, the human receives only the handoff payload, never the transcript, so it must be a self-contained structured record.
**Used for:** Guide 1.4 skill on compiling handoff summaries.

#### Key facts
- Guide fields: customer ID, root cause analysis, refund amount, recommended action. Some sources add actions already taken and an escalation reason.
- A prose note ("Customer needs help with their order") makes the human restart with the customer. A structured record lets them approve and close.
- Structured fields let a `PreToolUse` hook on `escalate_to_human` reject a record with missing fields, let an escalation-reason field route to the right queue, and stop a refused remedy from being offered again.
- Keep amounts exact to the cent.

#### Exam catches
- "See conversation" or attaching the raw transcript fails: the human agent lacks access to it, or has no time to read it.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Escalating to a human who can't see the chat | Structured summary: ID, root cause, amount, recommended action | Prose note; transcript link |

#### Remember
The human sees only what you hand over.

## Multi-concern requests and the case facts block {HIGH} [1.4, 5.1]
**What it is:** Split one message with several issues into distinct items, investigate them in parallel using shared facts, and send one unified resolution.
**Used for:** Guide 1.4 skill on decomposing multi-concern requests; guide 5.1 on persistent facts.

#### Key facts
- Example: a double charge on INV-0002 plus a missing delivery for ORD-0003 = a billing dispute and a delivery problem. Splitting them is the agent's job.
- One record per issue in a `=== CASE FACTS ===` block: verified customer, then each issue with exact IDs, amounts, dates and statuses. It sits outside summarised history and is sent with every request.
- Call order: `get_customer` first → `lookup_invoice` and `lookup_order` in the same turn → `process_refund` waits for the charge ID, `track_shipment` for the shipment ID → one reply.
- The reply covers each issue's ID and outcome and how they interact. It names anything still open and escalates only that issue.

#### Exam catches
- Answering only the last-named concern is the common miss. Two unrelated replies, or escalating the whole message, are also wrong.
- Two concerns are not by themselves an escalation trigger.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| One issue resolvable, policy silent on the other | One reply for both; escalate only the open issue | Escalate everything; reply only on the fixed part |
| Several issues in one message | Split, investigate in parallel with shared facts, one resolution | Handle sequentially in separate replies |

#### Remember
Split, investigate in parallel, answer once.

## Hooks: events and what each can do {HIGH} [1.5]
**What it is:** Hooks are your code that runs at fixed points in the loop: before a tool call, after it, when a prompt arrives, when Claude tries to stop.
**Used for:** The deterministic enforcement and normalisation patterns of 1.4 and 1.5 (detail in section 08).

#### Key facts
- `PreToolUse` runs before the call: allow, deny, ask, or rewrite the input. This is the guide's "tool call interception".
- `PostToolUse` runs after the call, before Claude sees the result: add context or replace the result (`updatedToolOutput`). This is the guide's "data normalization".
- `UserPromptSubmit` adds context. `Stop` can refuse the end of a turn. Others: `PostToolUseFailure`, `SubagentStart`, `SubagentStop`, `PreCompact`, `PermissionRequest`, `Notification`.
- Shape: `async def h(input_data, tool_use_id, context)`, registered as `hooks={"PreToolUse": [HookMatcher(matcher="Bash", hooks=[h])]}`. No matcher means every call.
- Return `{}` for no opinion. Deny with `hookSpecificOutput` containing `permissionDecision: "deny"` and a `permissionDecisionReason` that tells Claude what to do instead.
- Hooks run in your process, outside the context window, so they cost no tokens. Claude Code sets the same events in `settings.json` as shell commands.

#### Exam catches
- `PostToolUse` cannot stop a call; the tool already ran. Blocking needs `PreToolUse`.
- `systemMessage` in a hook output is shown to the user; `permissionDecisionReason` and `additionalContext` reach the model.

#### Snippet
```python
async def check_bash(input_data, tool_use_id, context):
    if "rm -rf /" in input_data["tool_input"].get("command", ""):
        return {"hookSpecificOutput": {"hookEventName": "PreToolUse",
                "permissionDecision": "deny",
                "permissionDecisionReason": "Destructive command"}}
    return {}
```

#### Remember
Pre = gate the call. Post = reshape the result.

#### Heads-up
- Docs details the guide doesn't test: `defer` as a fourth decision, deny > defer > ask > allow precedence, and a hook that throws "fails open" unless configured to block. Hook timeouts and TypeScript-only events are not exam material.

## PostToolUse normalisation of tool results {HIGH} [1.5]
**What it is:** A `PostToolUse` hook rewrites heterogeneous tool outputs into one shape before Claude reasons over them.
**Used for:** Guide 1.5's skill: Unix timestamps, ISO 8601 strings and numeric status codes from different MCP tools.

#### Key facts
- Example: `get_customer` returns `created: 1711843200` (Unix), `lookup_order` returns `"2026-03-31T00:00:00Z"` (ISO 8601), and `check_payment` returns `status: 200`. Each conversion Claude does is a fallible reasoning step.
- One hook, matched on tool names (e.g. `mcp__orders__.*`), returns `updatedToolOutput` with ISO timestamps and named statuses (`"ok"`). Its input is `input_data["tool_response"]`; returning `{}` leaves the result unchanged.
- Doing it in a hook covers every server, third-party ones included. Patching each server repeats work and is impossible for servers you don't own. Prompt instructions are mostly followed and waste reasoning.
- The same hook can drop irrelevant fields (trimming, section 17).
- Limits: `PostToolUse` cannot stop a call, undo its effects (an issued refund stays issued) or enforce order.

#### Exam catches
- "Instruct Claude to convert all timestamps to ISO" is less reliable than transforming in code.
- Expecting `PostToolUse` to block an action is a named trap; that is `PreToolUse`.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Agent mis-compares dates from tools with mixed formats | PostToolUse hook normalising to ISO 8601 | Prompt rule; ask each tool team to change |
| An action must be prevented | PreToolUse deny | PostToolUse |

#### Snippet
```python
async def normalize(input_data, tool_use_id, context):
    out = dict(input_data["tool_response"])
    if isinstance(out.get("created"), (int, float)):
        out["created"] = datetime.fromtimestamp(out["created"], tz=timezone.utc).isoformat()
    out["status"] = {200: "ok", 404: "not_found"}.get(out.get("status"), out.get("status"))
    return {"hookSpecificOutput": {"hookEventName": "PostToolUse",
                                   "updatedToolOutput": out}}
```

#### Remember
Post reshapes results; it never blocks.

## Prompt chaining vs dynamic decomposition {HIGH} [1.6, 1.1]
**What it is:** A fixed sequential pipeline (prompt chaining) when the steps are known up front, or adaptive decomposition when the next step depends on what was just found.
**Used for:** Guide 1.6 pattern-selection items.

#### Key facts
- The test: can the next step be derived from the request alone (→ chain), or only from the last result (→ adaptive)?
- Prompt chaining: e.g. extract → validate → enrich, or analyse each file then run a cross-file pass. One job per call, each step can be evaluated alone, runs are reproducible. Fits predictable multi-aspect reviews.
- Dynamic adaptive decomposition: plan the step you can name, let findings generate subtasks, re-plan as dependencies appear. Fits open-ended investigation; runs vary and are harder to evaluate.
- Pre-configured (code fixes the order at write time) vs model-driven (Claude picks each call at run time) is the 1.1 version of the same split.
- Engineering guidance: start with the simplest solution; add agentic complexity only when it measurably helps.

#### Exam catches
- An adaptive agent for a stable checklist is overkill; a fixed chain for open-ended debugging can't add a discovered step.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Every PR: check style, security, tests | Prompt chain | Adaptive agent "because it's more capable" |
| Investigate why latency spiked | Dynamic decomposition | Full fixed plan before exploring |

#### Remember
Steps known → chain. Steps discovered → adapt.

## Splitting a large review: per-file plus integration {HIGH} [1.6, 4.6]
**What it is:** Review many files as focused per-file passes for local issues, plus one separate integration pass for cross-file data flow. This avoids attention dilution.
**Used for:** Guide sample Q12.

#### Key facts
- Q12 symptom: one pass over 14 files gave detailed feedback on some files and superficial comments on others, missed obvious bugs, and flagged a pattern in one file while approving identical code in another.
- Root cause: attention dilution when many files are processed at once.
- Fix: per-file passes ("local issues only", parallelisable) → one integration pass fed the per-file findings verbatim plus the interfaces (types, imports, data flow), run last.
- Per-file passes give equal depth on file 1 and file 40 and stop contradictory findings on identical code.

#### Exam catches
- Q12 wrong options: a bigger-context or higher-tier model (more room, same dilution); making developers split PRs (shifts the burden); three passes with a 2-of-3 vote (suppresses bugs caught only intermittently).

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Large PR, uneven depth, contradictory findings | Per-file passes plus a cross-file integration pass | Bigger context; smaller PRs; consensus voting |

#### Remember
Many files → one pass each, then one pass across.

## Open-ended tasks: map, prioritise, adapt {HIGH} [1.6]
**What it is:** For a task like "add comprehensive tests to a legacy codebase", first map the structure, find the high-impact areas, then build a prioritised plan that changes as dependencies appear.
**Used for:** Guide 1.6 skill on open-ended decomposition.

#### Key facts
- Example: map with Glob and Grep → find untested modules → prioritise the riskiest (payments) → discover an external API dependency → add a mocking step → write tests.
- Mid-task dependencies get their own steps.
- Engineering post: orchestrator-workers fits work where the number of subtasks (e.g. files to change) isn't known in advance.

#### Exam catches
- Writing a complete plan before any exploration assumes knowledge you don't have yet.

## Sessions in the SDK: client, resume, compaction {MED} [1.7, 5.1]
**What it is:** The SDK keeps the conversation as a transcript on disk. You keep only a `session_id`, and compaction summarises older turns near the context limit.
**Used for:** Multi-turn apps and resuming work later (theory in section 09).

#### Key facts
- `ClaudeSDKClient` holds one session across several `client.query()` calls. Use it when the next message depends on the last reply.
- Plain `query()` starts a new session per call unless you pass `resume`. It fits one-off tasks and pipeline stages.
- Resume: save `ResultMessage.session_id`, then pass `resume=saved_id`. `continue_conversation=True` picks up the most recent session.
- Fork: `resume=id` plus `fork_session=True` gives a new session ID and leaves the original untouched.
- Compaction: near the limit, `PreCompact` fires and a summary replaces older messages. Exact numbers, dates and details can be lost (counter: the case facts block, section 17).

#### Exam catches
- A new `query()` per chat message loses the conversation.
- Sessions persist the conversation, not the filesystem. Forks share the real working directory.

## Resume, fork, or start fresh {HIGH} [1.7]
**What it is:** A session is a saved transcript, not a memory. Resume it when the prior context is still mostly valid, fork it to compare alternatives, or start fresh with a summary when its tool results are stale.
**Used for:** All of task 1.7.

#### Key facts
- `--resume <session-name>` continues a specific named conversation (guide 1.7). On resume, Claude treats the old tool results (file contents, test output) as current, and nothing rechecks the disk.
- Decision. Prior context mostly valid → resume, and tell it which files changed for targeted re-analysis. Comparing two approaches → `fork_session`, one branch each. Tool results stale → new session plus a structured summary.
- Targeted re-analysis: "src/payments.py and tests/test_payments.py changed; re-read only those, the rest still holds."
- Fresh-start summary: conclusions, not evidence. E.g. "15 gaps found, 3 fixed (files X, Y, Z); focus on the remaining 12; recheck findings tied to changed files."
- Guide 1.7: a new session with a structured summary is more reliable than resuming with stale tool results.

#### Exam catches
- Resuming silently after major code changes means the agent reasons from outdated file contents.
- Re-exploring everything after a small change wastes work; name the changed files.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Next day, a few files changed | Resume the named session and list the changed files | Silent resume; full re-exploration |
| Major refactor since the analysis | Fresh session with an injected structured summary | Resume with stale results |
| Compare two refactoring strategies from one analysis | `fork_session` once per branch | Resume the baseline twice; redo the analysis |

#### Remember
Valid → resume and say what changed. Stale → fresh plus summary. Compare → fork.

## Forking and named sessions: mechanics {MED} [1.7]
**What it is:** The identifiers and flags for continuing or branching sessions in the CLI and SDK.
**Used for:** Recognising real flags versus invented ones.

#### Key facts
- CLI: `--resume`/`-r` (ID or name), `--continue`/`-c` (most recent conversation in this directory), `--fork-session` (used with resume; new session ID).
- SDK: `resume=<session_id>`, `continue_conversation=True`, `fork_session=True` (TypeScript `forkSession`).
- Scripts: `claude -p ... --output-format json`, read `.session_id` with jq, then `--resume "$session_id"`.
- A fork copies the conversation and leaves the baseline untouched, so it can be forked again later.
- Forks share the real working directory; file edits in one fork are visible to all.

#### Exam catches
- Resuming the same baseline twice makes the second branch inherit the first branch's reasoning.
- The exam's "fork" is `fork_session`, not a skill's `context: fork` (section 11).

# 03 · Tool Design & MCP Integration (18%)
> Domains: D2 · Tasks: 1.2, 1.3, 1.4, 2.1, 2.2, 2.3, 2.4, 2.5, 4.3, 5.3, 5.4

## The tool definition: name, description, input_schema {HIGH} [2.1, 4.3]
**What it is:** Each tool is a dict with three keys: `name` (what your dispatcher matches), `description` (prose that decides whether and when Claude calls it) and `input_schema` (a JSON Schema that decides how Claude fills the arguments).
**Used for:** Writing tools Claude picks correctly and calls with valid arguments.

#### Key facts
- `description` drives selection (when, and when not). `input_schema` only shapes the arguments (how).
- `input_schema` always has top-level `"type": "object"` and `properties`, with a `description` on every field, `required` for fields that must always be sent, and `enum` for fixed sets.
- Use descriptive function and argument names; they become part of what Claude reads.
- Validate inputs and raise immediately with a clear message ("Expected YYYY-MM-DD"). Claude reads errors and often retries with corrected arguments.
- A generated schema (from a converter or from Claude) still needs every property description written and reviewed.
- Docs: detailed descriptions are the most important factor in tool performance; aim for 3–4+ sentences.

#### Exam catches
- Improving the `input_schema` does not fix wrong tool selection. Selection lives in the `description`.
- A property with no `description` leaves Claude guessing its meaning and format.

#### Snippet
```json
{"name": "add_duration_to_datetime",
 "description": "Adds a duration to a datetime. Use for future dates. Not for reading the current time.",
 "input_schema": {"type": "object",
   "properties": {"unit": {"type": "string", "enum": ["minutes", "hours", "days"],
                           "description": "Unit of time to add."},
                  "amount": {"type": "integer", "description": "How many units."}},
   "required": ["unit", "amount"]}}
```

#### Remember
Description = when. Schema = how. Name = which function.

## Descriptions are the selection mechanism {HIGH} [2.1]
**What it is:** Claude chooses among tools mainly by reading their descriptions. A minimal description makes selection unreliable among similar tools, whatever the name says.
**Used for:** The default first fix for any "wrong tool called" item (guide sample Q2).

#### Key facts
- A clear name with a minimal description is selected unreliably. A poor name with a detailed description is selected reliably.
- A complete description has six parts. WHAT: the job in plain terms. WHEN: the requests it handles. WHEN NOT: the boundary, naming the other tool. INPUTS: formats, with example queries. OUTPUTS: the returned fields. EDGE CASES: empty results, invalid input, limits.
- A boundary sentence names the requests to refuse and the tool to use instead, e.g. "Do NOT use for general knowledge questions; use `web_search`." Put it in both overlapping descriptions.
- Q2 case: `get_customer` ("Retrieves customer information") gets called for "check my order #12345" instead of `lookup_order` ("Retrieves order details"). Both descriptions are minimal and accept similar IDs.
- Q2 answer: expand each description with input formats, example queries, edge cases and when to use it versus the similar tool. It is a low-effort fix that hits the root cause.

#### Exam catches
- Q2 wrong options: 5–8 few-shot examples (token overhead on every request, root cause untouched); a keyword routing layer (over-engineered, bypasses language understanding); consolidating into `lookup_entity` (valid architecture, but too much for a first step).
- "First step" in a stem means the cheapest change that addresses the cause.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Similar tools, one-line descriptions, frequent misrouting | Expand descriptions with inputs, examples, boundaries | Few-shot; router; consolidation |
| Two tools contest the same requests | Boundary sentence in both descriptions naming the other tool | Rely on tool names |
| Agent must pick between internal KB and web search | WHEN NOT line: "not for general knowledge, use web_search" | Prompt rule listing keywords |

#### Remember
Fix the description before you build anything.

## Diagnosing misrouting: keywords, overlap, thin descriptions {HIGH} [2.1]
**What it is:** A diagnostic order for wrong-tool calls. Each cause has its own fix, and the wrong fix does nothing.
**Used for:** Items where the stem gives a specific clue (system prompt wording, near-identical descriptions).

#### Key facts
- Check in this order. A system-prompt keyword steers the choice → rewrite that instruction. Two tools claim the same work → rename one to its real domain and rewrite its description. Descriptions are minimal → expand both. Otherwise → split into named contracts.
- Overlap example (guide 2.1): `analyze_content` ("analyzes content and extracts key information") vs `analyze_document` (near-identical). Uploaded reports went to the web agent 45% of the time.
- Fix: rename `analyze_content` to `extract_web_results` with a web-specific description.
- Keyword example: "Always verify the customer with get_customer before answering account questions." The word "account" pulled `get_customer` first 78% of the time, even though descriptions were clear and distinct.
- Guide 2.1: review system prompts for keyword-sensitive instructions that can override well-written descriptions.
- Few-shot examples help only when two well-described tools still overlap on some ambiguous requests.

#### Exam catches
- Expanding only one tool's description while keeping both names leaves the collision in place.
- Adding negative examples to tool descriptions doesn't counter a keyword in the system prompt; rewrite the prompt line.
- When the stem says descriptions are minimal, the first step is to expand them, even though keyword checking comes first in the general flow.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Descriptions are clear, but a prompt word drags one tool | Rewrite the keyword-sensitive prompt instruction | Edit tool descriptions; add examples |
| Two tools with near-identical descriptions | Rename to the real domain and rewrite both | Add a third tool; raise temperature |
| Minimal descriptions | Expand both | Restructure the tools first |

#### Remember
Keyword → fix the prompt. Overlap → rename. Thin → expand.

## Split, consolidate, or neither {HIGH} [2.1]
**What it is:** Rules for restructuring tools when descriptions alone can't make the contract clear.
**Used for:** Items offering split, merge and description fixes side by side.

#### Key facts
- SPLIT when one tool promises several jobs with different inputs and outputs. Guide example: a generic `analyze_document` becomes `extract_data_points` (document + field list → named values), `summarize_content` (document + length → prose) and `verify_claim_against_source` (document + claim → supported or not).
- CONSOLIDATE when several tools do the same lookup for different record types and the list keeps growing. Example: one `lookup_entity` with an `entity_type` enum and an `identifier` string.
- NEITHER when the tools are right but the descriptions are minimal → expand the descriptions. Restructuring is not a first step.
- Replace a generic tool with a constrained one when misuse is the problem. Guide 2.3 example: `fetch_url` becomes `load_document`, which validates document URLs.
- Engineering guidance: build tools around agent tasks, namespace by service, and use unambiguous parameter names (`user_id`, not `user`).

#### Exam catches
- Consolidation is "a valid architectural choice" in Q2 but loses because it costs more than a first step warrants.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| One tool serves extraction, summary and verification | Split into purpose-specific tools with defined I/O | One richer description |
| Same-shape lookups multiply per record type | Consolidate with a type field | Keep adding tools |
| Document agent uses fetch_url to search | Constrained `load_document` that validates URLs | Prompt telling it not to search |

#### Remember
Many jobs → split. Same job, many types → merge. Thin text → expand.

## Tool errors inside the loop {MED} [2.2, 5.3]
**What it is:** Every call gets a result, failures included. A failure is a `tool_result` with `is_error: true` and a specific message Claude can act on.
**Used for:** Previewing the error taxonomy that D2 and D5 test in depth (sections 05 and 07).

#### Key facts
- Wrap each call in try/except. On failure return `"Error: <specific message>"` with `is_error: true`; never drop the result.
- Specific beats generic: "Expected YYYY-MM-DD" lets Claude fix the call; "Operation failed" does not.
- Retry transient errors (timeouts). Fix validation errors before retrying. Never retry business or permission errors.
- An access failure (needs a retry decision) is not a valid empty result (a successful query with no matches).
- Naming by layer: Messages API `is_error`; MCP result `isError` (the guide's term).

#### Exam catches
- Swallowing an exception and returning an empty list looks like success and leads to confident wrong answers.

## Structured error responses: isError plus metadata {HIGH} [2.2]
**What it is:** A failed MCP tool call returns a normal result with `isError: true` and a payload that tells the agent what kind of failure happened and whether a retry can help.
**Used for:** Guide 2.2 items on recovery decisions and wasted retries.

#### Key facts
- MCP has two error channels: protocol errors (JSON-RPC errors for unknown tools or malformed requests) and tool execution errors (`isError: true` results the model reads and can recover from).
- Four categories (guide 2.2). Transient (timeout, service unavailable): retry with backoff, bounded. Validation (bad input): fix the arguments, never resend unchanged. Business (policy violation): don't retry; explain and offer an option. Permission (access denied): don't retry; escalate.
- Metadata per guide 2.2: `errorCategory`, an `isRetryable` boolean, and a human-readable description.
- For business-rule violations, add `retriable: false` (same meaning as `isRetryable: false`), a customer-friendly explanation, and ideally an alternative (store credit, escalation).
- Uniform "Operation failed" responses stop the agent choosing between retry, fixing input, explaining and escalating.
- `errorCategory` and `isRetryable` are your own payload fields inside the result content; the MCP spec defines only `isError`.

#### Exam catches
- Raising a protocol-level exception for a business-rule failure means the model may never see the explanation.
- Client-side retry-with-backoff applied to every error wastes calls on errors that can never succeed.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Agent keeps retrying a refund blocked by policy | Business error, `isRetryable: false`, friendly explanation | Generic error; blanket retries |
| Agent can't tell timeouts from bad input | `errorCategory` plus `isRetryable` in every error | One "Operation failed" string |
| Agent must tell the customer why | Customer-friendly message in the error payload | Raw exception text |

#### Snippet
```json
{"isError": true,
 "content": [{"type": "text", "text": "{\"errorCategory\": \"business\", \"isRetryable\": false,
   \"message\": \"Refunds are available within 30 days of delivery.\",
   \"alternative\": \"Offer store credit or escalate for an exception.\"}"}]}
```

#### Remember
Say what failed, whether to retry, and what to tell the user.

#### Heads-up
- Field names differ by layer: `is_error` (Messages API `tool_result`), `isError` (MCP result), `errorCategory` / `isRetryable` (guide 2.2 tool payload), and failure type / attempted query / partial results (guide 5.3 subagent-to-coordinator). Guide 2.2's skills bullet lists errorCategory as transient/validation/permission; its knowledge bullet adds business.

## Access failure vs valid empty result {HIGH} [2.2, 5.3]
**What it is:** A query that ran and matched nothing is a finding. A query that never ran (timeout, denied) is a failure that needs a decision.
**Used for:** Both 2.2 and 5.3 test this distinction, and Q8 option C is its anti-pattern.

#### Key facts
- Rows matched: `isError: false` with results. Nothing matched: `isError: false` with `[]`. Both are findings to report.
- Timeout or denied: `isError: true` plus metadata. That is a decision to make (retry or escalate).
- Treating empty as failure wastes retries on a query that already succeeded.
- Treating failure as empty is worse: the agent reports "none found" for a search that never completed, and the report looks complete while hiding the gap.

#### Exam catches
- "Catch the timeout and return an empty result marked as success" is the silent-suppression anti-pattern (guide 5.3, Q8 C).

#### Remember
Empty is an answer; a timeout is not.

## tool_choice: auto, any, or forced {HIGH} [2.3, 4.3]
**What it is:** The request setting that decides whether Claude may reply in text, must call some tool, or must call one named tool.
**Used for:** Guaranteeing a tool call (structured output) or making one step run first.

#### Key facts
- `{"type": "auto"}`: the default when tools exist. Claude may answer in text.
- `{"type": "any"}`: must call a tool, Claude picks which. Use it when several extraction schemas exist and the document type is unknown.
- `{"type": "tool", "name": "extract_metadata"}`: must call that tool. Use it for a required first step, then return to `auto` on later turns.
- Decision flow: must a tool run at all? No → `auto`. Yes, but you don't know which → `any`. Yes, and you know which → forced.
- `any` forces a call, not the right call. If Claude picks the wrong tool, fix the descriptions.
- Forcing controls one request only, so it is not a prerequisite gate. Cross-turn order (verify before refund) needs a programmatic gate.
- Forcing a tool does not make Claude call a second tool in the same turn; chain later steps in follow-up requests.

#### Exam catches
- Leaving a forced `tool_choice` on every turn blocks Claude from ever giving a final text answer.
- Using `tool_choice` to cover for a vague description treats the symptom.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Must extract metadata before enrichment | Force `extract_metadata` on turn one, then `auto` | `any`; a prompt saying "call it first" |
| Unknown document type, several extraction tools | `tool_choice: any` | `auto` (may return prose); forcing one schema |
| Order must hold across the whole conversation | Programmatic prerequisite gate | Forced `tool_choice` |

#### Remember
auto may talk; any must call; forced calls exactly that one, once.

#### Heads-up
- Current API docs say some newer models reject `any` and forced choice with a 400, and manual extended thinking allows only `auto` or `none`. The guide tests `any` and forced selection as standard, so answer per the guide.

## How many tools per agent; selection is probabilistic {HIGH} [2.3, 1.4]
**What it is:** Every tool adds decision complexity, and even good selection is right most of the time, not every time.
**Used for:** Least-privilege tool design, and separating "which tool" problems from "which order" problems.

#### Key facts
- Guide 2.3: giving one agent 18 tools instead of 4–5 degrades selection reliability.
- Unused tools still put their descriptions into every request.
- Give each agent only the tools its role needs.
- Claude chooses each call, so tool order guided by prompts has a non-zero failure rate.
- When an order must hold, keep the loop and block the later call in code until its prerequisite ran (guide 1.4).

#### Exam catches
- A routing classifier controls which tools are available, not the order of calls (Q1 option D).
- Scripting the full sequence fails on cases you never enumerated.

#### Remember
4–5 tools per role; order that must hold goes in a gate.

## Permission gates: tools, allowedTools, modes {MED} [2.3, 1.3]
**What it is:** Three gates decide whether a call runs: availability (`tools`, `disallowed_tools`), auto-approval (`allowed_tools`), and the runtime decision (`permission_mode`, `can_use_tool`). Hooks run before all of them.
**Used for:** Reconciling the guide's "allowedTools restricts" framing with product behaviour.

#### Key facts
- `tools` decides what exists. `disallowed_tools` removes a tool, or denies matching calls with a scoped rule like `"Bash(rm *)"`.
- `allowed_tools` pre-approves listed tools. Unlisted tools fall through to the mode and callback.
- Modes: `default` (callback or user decides), `acceptEdits`, `plan` (no edits auto-approved), `dontAsk` (anything not pre-approved is denied), `bypassPermissions` (everything approved; hooks and deny rules still apply).
- A subagent that misuses tools → limit `tools` on its `AgentDefinition`.
- A hook deny holds in every mode, including `bypassPermissions`.

#### Exam catches
- For checks that must always run, use a `PreToolUse` hook. The `can_use_tool` callback is skipped for pre-approved calls and under `dontAsk`.

#### Heads-up
- The guide treats `allowedTools` (and skill `allowed-tools`) as restricting tools. Product docs say they pre-approve, and real restriction comes from `AgentDefinition.tools`, `tools`/`disallowed_tools`, or `dontAsk`. On the exam, use the guide's framing: the coordinator's allowedTools must include "Task", and allowed-tools limits a skill's tools.

## Scoped tools and the cross-role exception {HIGH} [2.3, 1.2]
**What it is:** Least privilege per role, plus one narrow cross-role tool for a frequent simple need. Complex cases still route through the coordinator.
**Used for:** Guide sample Q9 and any "agent misuses a tool outside its role" item.

#### Key facts
- Search tools go to the search agent, writing tools to synthesis, delegate and route tools to the coordinator. Prompts describe roles; only tool sets enforce them.
- A synthesis agent given search tools searches by itself, does it worse, and breaks separation of concerns (guide 2.3).
- Q9 setup: synthesis returns to the coordinator for every verification, adding 2–3 round trips per task and 40% latency. 85% of checks are simple (dates, names, statistics) and 15% need deeper work.
- Q9 answer: give synthesis a scoped `verify_fact` tool for simple lookups; complex checks keep going through the coordinator to the search agent.
- Replace generic tools with constrained ones that make misuse impossible (`fetch_url` → `load_document`).

#### Exam catches
- Q9 wrong options: all search tools for synthesis (over-provisioning); batching verifications to the end (later steps depend on verified facts); speculative pre-caching (can't predict what needs checking).

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Frequent simple cross-role need causing round trips | Scoped narrow tool (`verify_fact`); complex cases via coordinator | Full toolset; batching; caching |
| Agent uses a generic tool outside its role | Constrained tool that validates input | Prompt telling it not to |
| Every agent has every tool "for flexibility" | Restrict each agent to its role's 4–5 tools | Add a router |

#### Remember
Least privilege, plus one narrow tool for the 85% case.

## What MCP is: hosts, clients, servers {MED} [2.4]
**What it is:** A protocol that lets a service's tools be written once in a server and reused by every host. Claude still calls MCP tools through ordinary tool use.
**Used for:** Understanding where tool definitions live and why description quality still matters.

#### Key facts
- Without MCP, N apps × M services means N×M hand-written integrations. With MCP, one server per service is reused by every host.
- Roles: Host = the app using the model (Claude Code, Claude Desktop, your app). Client = the connector inside the host, one per server connection. Server = exposes one data source or capability and runs the calls.
- Claude never sees MCP. The host runs `tools/list` to fetch names and schemas, passes them to Claude, and relays Claude's `tool_use` as `tools/call`.
- MCP complements tool use; it doesn't replace it.
- Transports are stdio (a local subprocess) and HTTP (remote). Messages are identical on every transport.

#### Exam catches
- Hosting, networking and deployment of MCP servers are out of scope. Transport trivia rarely decides an item.

## Tools vs resources vs prompts {HIGH} [2.4]
**What it is:** MCP's three primitives, chosen by who decides when they are used: tools by the model, resources by the application, prompts by the user.
**Used for:** Guide 2.4's "expose content catalogs as resources" pattern.

#### Key facts
- Tools are model-controlled: Claude decides when to call. They take actions (like a POST).
- Resources are application-controlled, read-only content addressed by URI (like a GET). Your app fetches them and injects them up front.
- Prompts are user-controlled templates, often surfaced as slash commands.
- Resource URIs can be direct (`docs://documents`, lists everything) or templated (`docs://documents/{doc_id}`).
- Good catalog material (guide 2.4): issue summaries (ID, status, owner), documentation hierarchies, database schemas (so the agent doesn't guess table names).
- Payoff: the agent sees what data exists without exploratory tool calls. "Which document covers the budget?" takes 3 turns as tools and 1 turn with an injected catalog.
- Use a tool instead only when Claude must decide at run time whether to fetch.

#### Exam catches
- Leaving Claude to discover what exists through list-then-read tool calls wastes turns and context.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Agent spends calls discovering which docs or tables exist | Expose the catalog or schema as an MCP resource | More list tools; bigger context |
| Agent must take an action in a backend | MCP tool | Resource |
| Tested team workflow users trigger by name | MCP prompt (slash command) | Tool |

#### Remember
Tools act, resources inform, prompts are run by people.

## Adopt a community server or build your own {HIGH} [2.4]
**What it is:** Use an existing server for standard integrations; build a custom one only for team-specific needs.
**Used for:** Items offering "write a custom Jira server" next to "use the existing one".

#### Key facts
- Adopt for standard integrations (Jira, GitHub, Slack, Sentry, Playwright). The provider or community wrote, tested and maintains them.
- Build for an internal API nobody outside can wrap, a team-specific process, or tool contracts no existing server offers.
- Decision: standard integration, an existing server, and its tool design fits → adopt. Any "no" → build.
- In a custom server (FastMCP), tool and argument descriptions come from the decorator and pydantic `Field`. Skip a `Field` and Claude sees that argument undescribed.

#### Exam catches
- A custom server for a standard integration duplicates maintained work (guide 2.4 skill).

#### Remember
Standard → adopt. Team-specific → build.

## Configuring servers: project vs user scope, env vars {HIGH} [2.4]
**What it is:** Where MCP server config lives decides who gets it. Shared team servers go in the committed `.mcp.json`; personal or experimental servers go in `~/.claude.json`.
**Used for:** Guide 2.4 config items and secret-handling distractors.

#### Key facts
- Project scope: `.mcp.json` at the project root, version-controlled, shared with everyone who clones.
- User scope: `~/.claude.json`, personal, available across all your projects, not shared.
- Env var expansion in `.mcp.json`: `${GITHUB_TOKEN}`, or `${VAR:-default}` with a fallback. It works in `command`, `args`, `env`, `url` and `headers`. Each developer supplies their own token from the environment.
- CLI: `claude mcp add --scope user notes -- uv run server.py` (`--` separates Claude's options from the server command).
- Tools from all configured servers (project and user) are discovered at connection time and are available simultaneously.
- Document required env vars in the README.

#### Exam catches
- Hard-coding a token in `.mcp.json` commits a secret.
- Putting a personal experimental server in `.mcp.json` pushes it on the whole team.
- `~/.claude.json` is not shared and cannot be "committed for the team".

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Team needs a shared GitHub server with auth | `.mcp.json` with `${GITHUB_TOKEN}` | Token hard-coded; per-user setup |
| Developer wants to try a server privately | User scope in `~/.claude.json` | Add it to `.mcp.json` |
| Will project and personal servers both work? | Yes, both load into the same session | One overrides the other |

#### Snippet
```json
{"mcpServers": {"github": {
   "command": "npx", "args": ["-y", "@modelcontextprotocol/server-github"],
   "env": {"GITHUB_TOKEN": "${GITHUB_TOKEN}"}}}}
```

#### Remember
Shared → `.mcp.json` + `${VAR}`. Personal → `~/.claude.json`.

#### Heads-up
- Claude Code also has a `local` scope, the default for `claude mcp add`, stored in `~/.claude.json` for the current project only. That is why `--scope user` must be explicit for a cross-project personal server. The guide tests only project vs user.

## MCP tool naming and competing with built-ins {HIGH} [2.4, 2.1]
**What it is:** MCP tools appear as `mcp__<server>__<tool>`. If their descriptions are thin, Claude prefers built-ins like Grep over a more capable MCP tool.
**Used for:** Permission and hook matchers, and the guide 2.4 "agent greps instead of using our search tool" item.

#### Key facts
- Name format `mcp__github__get_issue`. The middle segment is your config key for the server, not the name the server calls itself.
- Permission patterns: `mcp__github` or `mcp__github__*` (all tools on a server), `mcp__github__get_*` (a prefix). Hook matchers use regex, e.g. `mcp__support__.*`.
- First use asks for approval; an allow rule in `settings.json` auto-approves.
- Each server adds tools, and more tools make selection less reliable.
- A description like "Search tool" loses to Grep. Fix it by stating capabilities (what it does that a built-in can't, e.g. semantic ranking), outputs (ticket id, status, assignee) and boundaries (for ticket questions, not for finding code).

#### Exam catches
- Disabling Grep to force the MCP tool hides the cause. Improve the MCP tool's description instead (guide 2.4 skill).

#### Remember
Thin MCP description → Claude greps instead.

## Built-in tools: Grep, Glob, Read, Write, Edit, Bash {HIGH} [2.5]
**What it is:** The Claude Code and Agent SDK built-ins for finding, reading and changing code, each with one clear job.
**Used for:** Scenario 4 (developer productivity) items asking which tool fits.

#### Key facts
- `Grep` searches file contents with a regex: all callers of a function, where an error message is produced, which files import a module.
- `Glob` matches file paths by pattern: `**/*.test.tsx`, `src/api/**/*`, `src/**/*.ts`.
- `Read` loads a whole file. `Write` creates a file or overwrites all of it.
- `Edit` replaces one part by matching anchor text that must occur exactly once (docs: `old_string` must be unique, or use `replace_all`).
- `Bash` runs shell commands: tests, builds, git.
- When `Edit` fails because the anchor is not unique (e.g. 3 matches in `handlers.py`), fall back to `Read` of the full file plus `Write` of the new contents (guide 2.5).
- Grep and Glob are read-only and need no permission prompt.

#### Exam catches
- Grep to find files by name (use Glob); Glob to find callers (use Grep); Write to change one line (use Edit).
- Retrying Edit with the same non-unique anchor just fails again.
- Running grep or find through Bash when the dedicated read-only tool exists.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Find every test file | Glob `**/*.test.*` | Grep; Read the tree |
| Find where `processRefund` is called | Grep for the name | Glob; Read every file |
| Edit fails: text matches several places | Read the file, then Write it | Retry Edit; Bash sed |

#### Remember
Grep = inside files. Glob = file names. Edit needs a unique anchor.

#### Heads-up
- Current Claude Code on macOS, Linux and WSL omits Glob and Grep by default and searches via Bash; naming them in the tool options restores them. The guide treats them as first-class tools.

## Incremental exploration and tracing wrappers {MED} [2.5, 5.4]
**What it is:** Build codebase understanding step by step: search for entry points, read only what matters, follow imports. Don't read everything up front.
**Used for:** Exploration items in scenario 4 and context-budget items in D5.

#### Key facts
- Order: Grep for entry points (definitions, exports) → Read the matching files → Grep imports and calls to follow the flow → Read the files that use it → repeat. Stop once the question is answered.
- Grep returns only matches; Read loads whole files. Reading all files up front fills context with code you may not need.
- Wrapper modules hide callers. If `parse_config` is re-exported as `load_settings` and `read_conf`, a search for `parse_config` finds only the two wrappers.
- Fix (guide 2.5): first list every exported name and alias, then Grep for each name across the codebase.

#### Exam catches
- A single-name search "finds all callers" only when there are no aliases.

## Built-in and custom tools in the SDK {LOW} [2.5, 2.4]
**What it is:** Which tools exist in a run and where each executes: built-ins in the Claude Code process, in-process `@tool` servers inside your app, external MCP servers as separate processes.
**Used for:** Choosing where a custom tool should live.

#### Key facts
- Read-only built-ins (`Read`, `Glob`, `Grep`) need no permission. `Write`, `Edit`, `Bash`, `WebSearch` and `WebFetch` do.
- `@tool` + `create_sdk_mcp_server(name="shop")` + `mcp_servers={"shop": ...}` → Claude calls it as `mcp__shop__get_order`.
- Only your SDK app uses the tool → in-process `@tool`. Shared with Claude Code sessions or other agents → external MCP server.
- Return `is_error: True` with actionable text ("check the ID"). An uncaught exception reaches Claude only as a raw message.
- `ToolAnnotations(readOnlyHint=True)` lets a call run in parallel with other read-only calls. It is metadata, not enforcement.

#### Exam catches
- Building a separate MCP server for a tool only your SDK app uses adds a process to run and maintain; an in-process `@tool` is enough.

# 04 · Claude Code Configuration & Workflows (20%)
> Domains: D3 · Tasks: 1.5, 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 4.3, 4.6, 5.4

## What the SDK loads from disk {LOW} [3.1, 3.6]
**What it is:** `setting_sources` decides whether a run loads user, project and local configuration (CLAUDE.md, skills, hooks, settings) or none.
**Used for:** Isolated CI or per-tenant runs vs agents that should follow the team's repo config.

#### Key facts
- `"user"` = `~/.claude/`. `"project"` = `<cwd>/.claude/` plus `CLAUDE.md`. `"local"` = `CLAUDE.local.md` and `.claude/settings.local.json`. `[]` loads none.
- Agent working in the team repo → `cwd=REPO_DIR, setting_sources=["project"]`.
- System prompt: omit it for a minimal tool-calling prompt; use the `claude_code` preset (with `append`) to behave like Claude Code; or pass a custom string.
- CLAUDE.md arrives via `setting_sources` and goes into the conversation, not the system prompt.

#### Exam catches
- Expecting a per-tenant or CI run to ignore host config by default; pass `setting_sources` explicitly.

#### Heads-up
- The default for an omitted `setting_sources` has changed between SDK versions. Pass it explicitly; the guide does not test this.

## The CLAUDE.md hierarchy {HIGH} [3.1]
**What it is:** Memory files at three levels (user, project, directory) that merge into one context. Only version-controlled files reach teammates.
**Used for:** Guide 3.1 placement and "new teammate doesn't get the rules" items.

#### Key facts
- User: `~/.claude/CLAUDE.md`, personal preferences for every project on this machine, not shared via version control.
- Project: `CLAUDE.md` at the root or `.claude/CLAUDE.md`, team conventions plus build and test commands, shared via version control.
- Directory: e.g. `services/api/CLAUDE.md`, one area's conventions, added on top of the project file.
- User and project files load at launch. Directory files load on demand, when Claude works with files in that directory.
- Levels are concatenated, not overridden: broadest first, each level adds specificity.
- `/init` drafts a starter project CLAUDE.md from the codebase.
- Also exist (recognise only): a managed policy file (org-wide, can't be excluded) and `CLAUDE.local.md` (personal per-repo notes, gitignored).

#### Exam catches
- Same commit, different behaviour across developers → the rule lives in some people's user-level files.
- Wrong diagnoses: a conflicting rule "overriding" it (levels merge), Claude "learning" habits, a stale cache.
- A directory CLAUDE.md does not replace the project file; both load.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| New team member doesn't get the conventions | Move the rule from user-level to the committed project CLAUDE.md | Ask each dev to copy it into ~/.claude |
| Personal style preference | `~/.claude/CLAUDE.md` | Project CLAUDE.md |

#### Remember
Shared only if committed: user files stay with the user.

## Diagnosing with /memory {HIGH} [3.1]
**What it is:** `/memory` lists the memory files loaded in the current session and opens them for editing.
**Used for:** Guide 3.1 skill on diagnosing inconsistent behaviour across sessions or machines.

#### Key facts
- Run it when behaviour differs across sessions, machines or teammates, and compare the lists.
- It reports what loaded; it changes no scope. Fix scope by moving the rule, e.g. `git add .claude/CLAUDE.md`.

#### Exam catches
- "Run /memory to share the rule with the team" is wrong: it shows, it doesn't move.

#### Heads-up
- Docs also offer `/context` to show loaded memory files. The guide's answer is `/memory`.

## Writing rules that hold {MED} [3.1]
**What it is:** CLAUDE.md is guidance, not enforcement. Every line loads every run and competes for attention, so rules must be checkable, few and specific.
**Used for:** Spotting the "add more emphasis" distractor family.

#### Key facts
- Make it checkable: "put new routes in `src/api/handlers`, one per file", not "follow best practices".
- Name the replacement: "use named exports", not just "don't use default exports".
- Emphasis works only by contrast: mark one or two critical rules IMPORTANT, not all of them.
- Docs: keep each CLAUDE.md under ~200 lines; longer files lower adherence.
- If a rule must never be broken, it needs a hook, not stronger words.

#### Exam catches
- A shouting block of "YOU MUST" bans and vague words ("clean", "properly") is the anti-pattern. More lines do not mean more compliance.

## Modular organisation: @imports and .claude/rules/ {HIGH} [3.1]
**What it is:** Split a large CLAUDE.md into topic files, either imported with `@path` or placed in `.claude/rules/`. This helps maintenance and ownership; it does not shrink context.
**Used for:** Guide 3.1 skills on @import per package and splitting a monolith.

#### Key facts
- Import syntax: `@` immediately followed by a path (`@./standards/testing.md`). Relative paths resolve from the importing file. Imports nest a few levels deep.
- Per-package imports (guide 3.1): `api/CLAUDE.md` imports `@../standards/api-conventions.md` and `@../standards/testing.md`; `frontend/CLAUDE.md` imports react patterns and the shared testing file. Maintainers choose what each package needs.
- `.claude/rules/` holds topic files (`testing.md`, `api-conventions.md`, `deployment.md`) as an alternative to one monolithic CLAUDE.md. A rule file without frontmatter loads every session, just like CLAUDE.md.
- One file vs CLAUDE.md plus four imports = the same total context, all loaded at launch.

#### Exam catches
- Splitting or importing does not reduce token usage. Only path-scoped rules (next topic) load conditionally.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| 500-line CLAUDE.md, rules hard to find and own | Topic files in `.claude/rules/` or `@` imports | Expect it to cut tokens |
| Each package needs different standards | Each package's CLAUDE.md imports only its relevant files | Everything in root CLAUDE.md |

#### Remember
Imports organise; they don't shrink.

## SKILL.md and its frontmatter {HIGH} [3.2]
**What it is:** A skill is an on-demand procedure at `.claude/skills/<name>/SKILL.md`. Its name and description are always loaded; its body loads only when the skill is invoked or matched.
**Used for:** Guide 3.2 frontmatter items: `context: fork`, `allowed-tools`, `argument-hint`.

#### Key facts
- `name`: the identifier, run as `/name`. `description`: what plus when ("Use after editing source, before opening a PR"); it loads every session, so keep it short.
- `allowed-tools`: per the guide, restricts which tools the skill can use. E.g. a verify skill gets `Read`, `Grep`, `Glob`, `Bash` but no Write or Edit; a migration skill is limited to file-write operations to prevent destructive actions.
- `argument-hint`: prompts the developer for a required parameter when they invoke the skill without arguments. Arguments arrive as `$ARGUMENTS`.
- `context: fork`: runs the skill in an isolated sub-agent context (next topic).
- Progressive loading: no match → zero body tokens. Supporting files (e.g. `reference.md`) load only when the body says to read them.

#### Exam catches
- A description that only restates the name gives Claude nothing to match, so the skill runs only when typed.

#### Snippet
```markdown
---
name: verify
description: Check a change is shippable. Use after editing source or before a PR.
context: fork
allowed-tools: ["Read", "Grep", "Glob", "Bash"]
argument-hint: "Path or package to verify"
---
```

#### Heads-up
- Product docs say `allowed-tools` pre-approves (no permission prompt) rather than restricts, and `argument-hint` mainly shows in autocomplete. The guide treats them as restricting tools and prompting for parameters; answer per the guide.

## context: fork for verbose or exploratory skills {HIGH} [3.2]
**What it is:** `context: fork` runs the skill in an isolated sub-agent context. Only its result returns, so verbose output and exploration don't pollute the main conversation.
**Used for:** Guide 3.2 skill on isolating codebase analysis and brainstorming.

#### Key facts
- Example: `/verify src/api` runs the suite, reads the diff and checks tests in a forked context. Only one paragraph comes back ("three gates green").
- Use it for verbose output (codebase analysis) or exploratory context (brainstorming alternatives whose rejected ideas would otherwise steer the implementation).
- The forked skill doesn't see the conversation history, so the SKILL.md body must state the task.

#### Exam catches
- Failing fixes for a verbose skill: a cheaper model (same length), splitting into three skills (same total output), summarising at the end (the full output already entered context), telling Claude to ignore what it read.
- Not the same as `fork_session`, which branches a session's history.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Analysis skill bloats the session and Claude loses the task | Add `context: fork` | Summary at the end; split the skill |
| Rejected brainstorm ideas keep steering the implementation | Run brainstorming with `context: fork` | Tell Claude to ignore them |

#### Remember
Noisy skill → fork it; only the result comes home.

## Project vs user commands {HIGH} [3.2]
**What it is:** A slash command is a prompt-template file. Its directory decides who has it: `.claude/commands/` in the repo is shared; `~/.claude/commands/` is personal.
**Used for:** Guide sample Q4.

#### Key facts
- `.claude/commands/review.md` → `/review` for every developer on clone or pull, with later edits too.
- `~/.claude/commands/` follows you into every repo but reaches nobody else.
- The body is read as if typed; `$ARGUMENTS` is everything after the command name.

#### Exam catches
- Q4 wrong options: `~/.claude/commands/` (personal), CLAUDE.md (instructions, not commands), `.claude/config.json` with a commands array (doesn't exist).

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Team /review command available after clone | `.claude/commands/review.md` committed | ~/.claude/commands; CLAUDE.md; config.json |

#### Remember
Team command → `.claude/commands/`, committed.

#### Heads-up
- Newer Claude Code merges commands into skills (a `.claude/skills/` entry also gives `/name`, and the commands directory still works). The guide keeps them separate; answer `.claude/commands/`.

## Personal variants of shared skills {MED} [3.2]
**What it is:** Customise a team skill by creating your own copy in `~/.claude/skills/` under a different name.
**Used for:** Guide 3.2 knowledge on personal customisation without affecting teammates.

#### Key facts
- Correct: `~/.claude/skills/my-commit/`. You run `/my-commit`, and the shared `/commit` keeps receiving team updates.
- A same-named personal skill shadows the project one: you stop seeing team improvements, and the repo can't show why.

#### Exam catches
- Wrong: editing the shared skill, adding a username condition to it, or using a frontmatter "override" key (no such field).

## Which surface owns which rule {HIGH} [3.2, 3.1, 1.5]
**What it is:** Put each rule where its failure mode is acceptable: hooks for never-skip rules, CLAUDE.md for every-task standards, skills for one kind of task, path rules for file types.
**Used for:** Guide 3.2 skill on choosing skills vs CLAUDE.md, combined with the hook principle.

#### Key facts
- Decision order: must it never be skipped? → hook in `settings.json`. Applies to every task? → CLAUDE.md. Applies to one kind of task? → skill. Applies to a file type? → `.claude/rules/` with `paths`.
- CLAUDE.md and skills are instructions (probabilistic). A hook fires on its event regardless of Claude's judgement (deterministic).
- Example: "never run a migration against production". As a CLAUDE.md line it holds on most runs; as a skill it is never consulted unless invoked; as a `PreToolUse` hook on Bash it is blocked every time.
- Misplacement costs: a must-never rule as an instruction fails sometimes; an every-task rule in a skill applies only when invoked; a one-task procedure in CLAUDE.md loads into unrelated sessions.

#### Exam catches
- Rewording or adding YOU MUST never turns guidance into enforcement. Moving universal standards into skills is the opposite error: they load only on invocation.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| 400-line CLAUDE.md mixing standards with PR, deploy and migration procedures | Keep standards; move each workflow into its own skill | Move the standards into skills too |
| Must-never rule sometimes ignored | Hook | Reword; add IMPORTANT |
| Universal coding standard | CLAUDE.md | Skill |

#### Remember
Never-skip → hook. Always → CLAUDE.md. Sometimes → skill. By file type → path rule.

## Path-specific rules {HIGH} [3.3]
**What it is:** A `.claude/rules/` file whose YAML frontmatter has a `paths` list of globs. It loads only when Claude works on a matching file, wherever that file sits.
**Used for:** Guide sample Q6 and every "conventions for a file type spread across directories" item.

#### Key facts
- Format: frontmatter `paths: ["terraform/**/*"]` or `paths: ["**/*.test.tsx", "**/*.test.ts"]`. `**` means any depth of folders.
- No frontmatter → loads every session. With `paths` → loads only for matching files, which cuts irrelevant context and tokens.
- Glob vs directory file: `**/*.test.tsx` matches `Button.test.tsx`, `Cart.test.tsx` and `Modal.test.tsx` in three folders with one rule. A `src/components/CLAUDE.md` covers one folder (non-test files too) and can't reach the others.
- Placement: tied to a file type → glob rule; tied to one directory → directory CLAUDE.md; every task → root CLAUDE.md.
- Docs: a path rule loads when Claude reads, writes or edits a matching file, so it is not active at session start.

#### Exam catches
- Q6 wrong options: all conventions in root CLAUDE.md under headers (relies on Claude inferring the section); skills per code type (need invocation or Claude choosing to load them, not automatic); a CLAUDE.md in each subdirectory (directory-bound, can't follow files spread everywhere).
- "Automatically" in a stem points to a deterministic path match.
- A rule that never seems to load → check the glob against the exact path. Rewording doesn't help.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Test files spread across the codebase need common conventions | `.claude/rules/testing.md` with `paths: ["**/*.test.tsx"]` | Subdirectory CLAUDE.md files; skills; root headers |
| Reduce token usage of area-specific rules | Add `paths` frontmatter | `@` imports |

#### Snippet
```markdown
---
paths: ["**/*.test.tsx", "**/*.test.ts"]
---
Use React Testing Library. Test behaviour, not implementation.
Use data factories instead of hardcoded fixtures.
```

#### Remember
Convention follows file type → glob rule.

## Plan mode vs direct execution {HIGH} [3.4]
**What it is:** Plan mode explores and designs before any edit; direct execution edits at once. Choose by the task's complexity as stated in the stem.
**Used for:** Guide sample Q5 and the 3.4 examples.

#### Key facts
- Plan mode (guide 3.4): large-scale changes, multiple valid approaches, architectural decisions, multi-file modifications. Claude reads and proposes; nothing is written until you accept the plan.
- Direct execution: simple, well-scoped changes, e.g. a single-file bug fix with a clear stack trace, or adding one date-validation conditional.
- Guide examples for plan mode: microservice restructuring, a library migration affecting 45+ files, choosing between integration approaches with different infrastructure needs.
- Signals: complex architecture, alternative approaches, large file count, multi-step exploration. Any one → plan mode.
- Enter with `claude --permission-mode plan` or Shift+Tab. SDK: `permission_mode="plan"`.

#### Exam catches
- Q5 wrong options: start direct and let boundaries emerge (late dependencies cause rework); direct with exhaustive upfront instructions (structure decided before exploring); start direct and switch if complexity appears (it's already stated).
- Plan mode for a typo fix is pure overhead.
- Different infrastructure needs → plan mode, even if the final code change is small.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Monolith to microservices, boundaries undecided | Plan mode first | Direct; "switch if needed" |
| Date field accepts 31 Feb; stack trace points to one function | Direct execution | Plan mode |
| Add Slack: webhook vs bot token vs full app | Plan mode | Copy the existing pattern directly |

#### Remember
Stated complexity → plan. One clear fix → direct.

## Plan, then execute {MED} [3.4]
**What it is:** Use plan mode to investigate and design, review the plan, then switch to direct execution in the same session to implement it.
**Used for:** Guide 3.4 skill on combining the two modes.

#### Key facts
- Example: plan a library migration (map dependencies, write the plan), approve it, then implement with the findings still in context.
- Plan review is the cheapest point to catch a wrong assumption: you edit paragraphs, not 45 changed files.

#### Exam catches
- Starting a fresh prompt for implementation loses the plan's findings.

## The Explore subagent {HIGH} [3.4, 5.4]
**What it is:** A built-in read-only subagent that runs verbose discovery in its own context and returns a summary, preserving the main conversation's context.
**Used for:** Guide 3.4 and 5.4 items on context exhaustion during multi-phase tasks.

#### Key facts
- Example: a 120-file "wrap every API call" job. Discovery goes to Explore (no Write or Edit); hundreds of call sites stay there; one summary returns; design and implementation happen in the main conversation.
- Use it for foreseeable verbose discovery: call-site listings, all test files, dependency traces.
- Explore vs `/compact`: Explore prevents the bloat; `/compact` cleans up after discovery has already filled the main window.

#### Exam catches
- Running every phase in the main conversation and compacting when full is the weaker option when the verbosity was foreseeable.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Multi-phase task, discovery phase will be huge | Delegate discovery to the Explore subagent | Do it in main context; bigger window |

#### Remember
Explore keeps the noise out; only the summary comes back.

## Concrete input/output examples {HIGH} [3.5]
**What it is:** When prose descriptions of a transformation are interpreted inconsistently, give 2–3 concrete input/output examples.
**Used for:** Guide 3.5 knowledge on the most effective way to communicate a transformation.

#### Key facts
- Pick examples that settle several things at once (format, separator, century), use real representative inputs, and target the cases Claude gets wrong.
- Spell out edge cases as examples: `null` → `null`, not an empty string or today's date. For a migration script that mishandles nulls, give that input and its expected output (guide 3.5).

#### Exam catches
- Failing fixes: more precise prose (still prose), JSON-schema validation (checks shape, not the transformation), asking Claude to explain its understanding (reveals the mismatch, doesn't fix it).

#### Snippet
```text
"March 31, 2026" -> "2026-03-31"
"3/31/26"        -> "2026-03-31"
null             -> null
```

## Test-driven iteration and the interview pattern {HIGH} [3.5]
**What it is:** Two techniques. Write tests first and iterate by feeding failures back. Or have Claude interview you before implementing, to surface considerations you missed.
**Used for:** Guide 3.5 skills.

#### Key facts
- Test-driven: write tests covering expected behaviour, edge cases and performance (as assertable numbers) before implementation; then share each failing assertion (input, expected, actual) until all pass.
- Tests written after the code aren't test-driven. Clear the old attempt so the tests aren't fitted to it.
- Interview pattern: ask Claude to question you first. E.g. for API caching: TTL or event-based invalidation? Is stale data acceptable when the cache is down? Per-user or global?
- Use the interview for unfamiliar domains, non-obvious implications (cache invalidation, failure modes), or several viable approaches that depend on context only you have.

#### Exam catches
- Implementing straight away in an unfamiliar domain skips the considerations the interview would surface.

## Interacting vs independent issues {HIGH} [3.5]
**What it is:** If fixing one problem changes another, send them all in one detailed message; if they are independent, fix them one at a time.
**Used for:** Guide 3.5 knowledge on single-message vs sequential iteration.

#### Key facts
- Interacting: raising a timeout breaks the retry budget, and fixing the budget breaks the timeout. Describe both together.
- Independent: one per iteration (fix, verify, next), so each new failure can be traced to its change.

#### Exam catches
- Fixing interacting bugs one at a time makes each fix break another; batching unrelated fixes produces an untraceable diff.

#### Remember
Coupled → together. Separate → one by one.

## Permission modes for unattended runs {LOW} [3.6]
**What it is:** Permission modes set how much Claude may do without asking. For CI, the run must never wait for a person.
**Used for:** Ruling out `bypassPermissions` distractors.

#### Key facts
- `plan`, `default` and `acceptEdits` assume someone answers prompts. `dontAsk` denies anything not pre-approved, so a CI job never stalls. `bypassPermissions` is only for isolated containers.
- `Bash(git diff *)` allows `git diff ...` but not `git diff-index`.

#### Exam catches
- "It never prompts" doesn't justify `bypassPermissions` for CI; it removes every safeguard except hooks and deny rules.

#### Heads-up
- The guide's answer for a CI job hanging on input is simply `-p` (Q10). Permission-mode internals are product detail.

## Headless runs with -p {HIGH} [3.6]
**What it is:** `-p` (or `--print`) runs Claude Code non-interactively. It processes the prompt, prints the result to stdout and exits, so a pipeline never waits for input.
**Used for:** Guide sample Q10.

#### Key facts
- Without `-p`, the CLI waits for someone to type, and the CI job hangs.
- `-p` accepts stdin (pipe in a diff or build log) and exits non-zero on failure, so the pipeline can branch.
- Spell out every needed flag: `--allowedTools`, `--permission-mode`, `--max-turns` (a safety cap), `--output-format`, `--json-schema`.

#### Exam catches
- Q10 wrong options: `CLAUDE_HEADLESS=true` (doesn't exist), `--batch` (doesn't exist), and redirecting stdin from `/dev/null` (a Unix workaround, not the documented way).

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| CI job hangs waiting for interactive input | `claude -p "..."` | CLAUDE_HEADLESS; --batch; < /dev/null |

#### Remember
CI → `-p`. Anything else in the options is invented.

## Structured CI output: --output-format json and --json-schema {HIGH} [3.6, 4.3]
**What it is:** Use `--output-format json` with `--json-schema` to get machine-parseable findings that a script can post as inline PR comments.
**Used for:** Guide 3.6 skill on structured findings.

#### Key facts
- `--output-format` values: `text` (default prose), `json` (one object: result, `session_id`, metadata), `stream-json` (newline-delimited events).
- With `--json-schema`, the validated object arrives in `structured_output`. Check that it is present.
- A finding shape for inline comments: `location` (file and line), `issue`, `severity`, `suggested_fix`. One comment per finding, placed on its line.
- Prose names no file or line, so a script can't place it.
- The official GitHub Action (`anthropics/claude-code-action`) runs the same headless flags via `claude_args` on PR events.

#### Exam catches
- Asking for "JSON in the prompt" and regex-parsing it is less reliable than a schema.

#### Snippet
```bash
claude -p "Review the diff against CLAUDE.md criteria" \
  --output-format json --json-schema "$(cat review-schema.json)" \
  --max-turns 6 | jq '.structured_output.findings[]'
```

## CLAUDE.md as CI context {HIGH} [3.6, 3.1]
**What it is:** CI-invoked Claude Code gets project context (testing standards, fixture conventions, review criteria) from the committed CLAUDE.md.
**Used for:** Guide 3.6 knowledge and the skill on documenting test standards.

#### Key facts
- Put review standards in CLAUDE.md, not in workflow YAML (invisible to local runs) or pasted into every prompt.
- Document testing standards there too: runner and test location, required tests per handler, available fixtures to reuse, and what makes a test valuable. This raises test-generation quality and cuts low-value tests.

#### Exam catches
- Standards pasted into the workflow YAML or into each prompt drift and are invisible to local runs; commit them in CLAUDE.md.

#### Heads-up
- `--bare` skips CLAUDE.md, hooks, skills and MCP servers, and docs recommend it for scripted runs. The guide assumes `-p` runs load CLAUDE.md for CI context; answer per the guide.

## Independent review instance in CI {HIGH} [3.6, 4.6]
**What it is:** The session that generated code is a poor reviewer of it. Review with a fresh, independent instance given the diff and the criteria but none of the generator's reasoning.
**Used for:** Guide 3.6 session context isolation and 4.6.

#### Key facts
- The generating session keeps its own reasoning in context and tends not to question decisions it already justified.
- Give the reviewer the committed diff plus the CLAUDE.md criteria. Use a new session for each PR.

#### Exam catches
- `--resume` of the generating session for review is the trap. Same-session "review your changes" is self-review.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Review code Claude just generated | Fresh independent instance with diff and criteria | Resume the generator; ask it to double-check |

## Re-reviews after new commits {HIGH} [3.6]
**What it is:** When new commits arrive on a reviewed PR, include the prior findings in context and instruct Claude to report only new or still-unaddressed issues.
**Used for:** Guide 3.6 skill on avoiding duplicate comments.

#### Key facts
- Resolved findings are omitted, still-open ones are reported once (the first comment stays), and newly introduced issues get new comments.

#### Exam catches
- Failing shortcuts: post-filtering by matching text (can't tell fixed from still broken); reviewing only the latest push's files (misses earlier open issues).

## Test generation without duplicates {HIGH} [3.6]
**What it is:** Give test generation the existing test files for the changed code plus the CLAUDE.md standards, so it fills only real gaps.
**Used for:** Guide 3.6 skill on avoiding duplicate test scenarios.

#### Key facts
- Symptom: Claude proposes 10 tests and developers mark 6 as already covered, because Claude saw only the diff.
- Two inputs: (1) the existing test files, selected per run by the workflow; (2) CLAUDE.md with runner, fixtures and value criteria. With only one of them, duplicates or low-value tests still get through.

#### Exam catches
- Asking for fewer tests, only edge cases, or filtering by test names doesn't fix the missing context.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Generated tests duplicate existing coverage | Put existing test files in context | Ask for fewer tests; filter names |
| Tests ignore project fixtures | Document fixtures and standards in CLAUDE.md | Repeat them in every prompt |

#### Remember
Show it the suite and the standards, and it fills the gaps.

# 05 · Prompt Engineering & Structured Output (20%)
> Domains: D4 · Tasks: 2.1, 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 5.2, 5.5

## Explicit criteria over vague instructions {HIGH} [4.1]
**What it is:** Replace adjectives ("accurate", "conservative", "high-confidence") with categorical report and skip rules phrased as pass/fail tests for a finding.
**Used for:** Guide 4.1 and scenario 5 false-positive items.

#### Key facts
- Guide example: "flag comments only when claimed behaviour contradicts actual code behaviour" beats "check that comments are accurate".
- The vague prompt flagged TODOs and correct comments, missed the real contradiction, and judged differently on reruns.
- Criteria anatomy: report bugs and security issues; skip minor style and deliberate local patterns. The explicit do-NOT-flag list is the main false-positive killer.
- "Be conservative" or "only report high-confidence findings" makes Claude invent a threshold that shifts between runs. Self-reported confidence is poorly calibrated.

#### Exam catches
- Keeping the vague rule and adding a confidence threshold, a pre-filter or more data doesn't fix precision.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Reviewer flags too many false positives | Explicit report and skip criteria | "Be conservative"; confidence > 0.8 filter |

#### Snippet
```text
Flag a comment ONLY if it contradicts the code or names something that doesn't exist.
Do NOT flag: stylistic staleness, minor wording, missing comments.
```

#### Remember
Categories, not adjectives.

## Severity definitions with code examples {HIGH} [4.1]
**What it is:** Define each severity level with a definition and a concrete code example so classification stays consistent.
**Used for:** Guide 4.1 skill on consistent severity.

#### Key facts
- Critical: a runtime failure users hit (a null pointer while processing a payment). High: a security vulnerability (SQL injection, missing authorisation check). Medium: a logic bug with no immediate impact (off-by-one). Low: code quality (duplication).
- The rule generalises; the example pins the scale so it can't drift.

#### Exam catches
- Similar issues rated differently → define the levels with examples, not "be consistent".

## Noisy categories and developer trust {HIGH} [4.1]
**What it is:** High false-positive categories make developers ignore the whole report, accurate findings included. Temporarily disable them while their prompts are fixed.
**Used for:** Guide 4.1 skill on restoring trust.

#### Key facts
- Example: style 52% false positives and documentation 48%, versus security 8%. Developers stop reading everything, and the accurate security findings go unread.
- Recovery: disable the noisy categories now; keep security and correctness at full strength; improve their criteria and examples offline; test on held-out findings; then re-enable.

#### Exam catches
- Wrong: lowering strictness everywhere (throttles security too); improving the categories while they stay live (right fix, wrong order); adding confidence scores (the false positives stay).

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Developers ignore the reviewer because of noisy style findings | Disable high-FP categories temporarily; fix offline | Reduce strictness globally; keep all on |

#### Remember
Switch off the noise first; trust follows.

## Few-shot examples for format consistency {HIGH} [4.2]
**What it is:** When detailed instructions still produce inconsistent output, show complete examples of the desired output. That is the most effective fix (guide 4.2).
**Used for:** Guide 4.2 knowledge and the format skill.

#### Key facts
- "Always include concrete fix suggestions" left some findings vague. An instruction must be interpreted; an example shows the finished output.
- Example finding: `location` (file and line), `issue` (the specific defect), `severity` (one of your levels), `suggested_fix` (a concrete change).
- Wrap examples in tags, after the criteria and before the input. A schema can require the keys; the example shows what good values look like.
- Use 2–4 targeted examples (guide). Which cases you pick matters more than the count.

#### Exam catches
- Rewriting the instruction more firmly leaves the variation in place.

#### Heads-up
- Docs suggest 3–5 examples; the guide says 2–4 (and 2–3 input/output examples in 3.5). Use the guide's numbers.

## Few-shot for ambiguous cases and generalisation {HIGH} [4.2, 5.2]
**What it is:** Examples aimed at the boundary, each with a short reason for the chosen action, let Claude generalise judgement to new cases.
**Used for:** Guide 4.2 skills on ambiguous scenarios and false-positive reduction.

#### Key facts
- Boundary pairs: do NOT flag `x.active` (idiomatic truthiness) vs FLAG `x.active == true` (loose equality). Contrasting acceptable code with a genuine issue reduces false positives.
- Tool choice: "My order is broken" → `get_customer` → `lookup_order`, because "broken" may mean damaged. "Get me a manager" → `escalate_to_human` immediately, because a human was requested. The Why line is what transfers.
- Use the same idea for branch-level test-coverage gaps and escalation boundaries.
- Examples let the model generalise to patterns it never saw, rather than matching only listed cases.

#### Exam catches
- Examples of obvious cases Claude already handles add tokens but teach no boundary.

## What few-shot cannot fix {MED} [4.2, 2.1]
**What it is:** Examples settle boundaries. They can't define a category nobody named, supply missing evidence, or fix thin tool descriptions.
**Used for:** Choosing between "add examples" and the real root cause.

#### Key facts
- No criteria for what counts as a defect → write criteria first.
- Claude can't see the tests, findings or tool behaviour → put them in context.
- Minimal tool descriptions → expand them (Q2). Examples cost tokens on every request without fixing the cause.

#### Exam catches
- Adding examples when the stem says descriptions are minimal or criteria are undefined treats a symptom (Q2 option A).

## Extraction across document layouts {HIGH} [4.2, 4.4]
**What it is:** Use one worked example per document layout so Claude finds values wherever they sit, and distinguish "value missed" from "value absent".
**Used for:** Guide 4.2 skills on varied document structures and empty or null required fields.

#### Key facts
- Layouts: inline citations ("42% (Smith, 2023)") vs bibliographies ("42%. [1]"); methodology sections vs details embedded in prose. Give one example each in one prompt, with the same output keys every time.
- Informal measurements ("two handfuls"): examples work better than rules. Keep `amount`, `original_text` and `precision` so a reviewer can check the conversion.
- Empty field with the value on the page → a recognition problem: add an example from that layout, or retry naming the error.
- Value not in the source → not repairable: record it as absent (null) or request the missing document.

#### Exam catches
- Firmer instructions don't fix an unrecognised layout. A "don't make things up" retry on an absent value pressures Claude into fabricating one.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Required field empty for one document format | Few-shot example extracting from that format | Firmer instructions |
| Value lives in a document not provided | Null or flag; request the document | Retry harder |

## tool_use with a JSON schema: the reliable approach {HIGH} [4.3]
**What it is:** Define an extraction tool whose `input_schema` is the record you want, make Claude call it, and read the data from the `tool_use` block's `input`.
**Used for:** Guide 4.3: the most reliable approach to schema-compliant output.

#### Key facts
- Prompt-only JSON fails: chatty text or markdown fences break parsing, fields vary, and absent values get invented.
- Flow: document + `tools` + `tool_choice` → a `tool_use` block → read `block.input` (already a dict). For a pure extraction call, no `tool_result` needs to be sent.
- Locate the `tool_use` block by type, not position.
- Use `tool_choice` for extraction: forced `{"type": "tool", "name": "extract_invoice"}` for one known schema; `{"type": "any"}` for several schemas and an unknown document type (`block.name` tells you which); force `extract_metadata` first, then `auto`, when it must precede enrichment.

#### Exam catches
- "Ask for JSON and parse the text" loses to tool use with a schema.
- `auto` may return prose; forcing one schema mis-shapes other document types.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Downstream system needs guaranteed-parseable records | Extraction tool with a JSON schema, read `tool_use.input` | Prompt for JSON; regex repair |
| Invoices, contracts and receipts arrive at one endpoint | One tool per type plus `tool_choice: any` | `auto`; forcing one tool |

#### Remember
The schema is a tool; the record is its input.

#### Heads-up
- APIs also offer structured outputs (`output_config.format`, `client.messages.parse`, Agent SDK `output_format` → `structured_output`). The guide names tool_use with a JSON schema as the reliable approach, so prefer that option on the exam.

## Strict schemas: syntax vs semantic errors {HIGH} [4.3, 4.4]
**What it is:** A strict schema guarantees well-formed, correctly typed output. It never guarantees the values are right.
**Used for:** Guide 4.3 and 4.4 distinctions.

#### Key facts
- Syntax or structural errors (missing field, wrong type, broken brace) are eliminated by tool use with strict schemas.
- Semantic errors remain: line items that don't sum to the total, a date in the vendor field, a value never printed.
- `strict: true` on a tool requires `additionalProperties: false`, and doesn't enforce `minimum` or `maximum`. Check ranges in code.
- Validate meaning in code (e.g. Pydantic validators) after parsing.

#### Exam catches
- A tighter schema can't fix totals that don't reconcile; that needs validation in code plus a retry with the error.

#### Remember
Strict kills syntax errors, not wrong answers.

## Schema design for missing and ambiguous data {HIGH} [4.3]
**What it is:** Give the schema sanctioned ways to say "not present", "unclear" and "other", or the model fabricates values to satisfy required fields.
**Used for:** Guide 4.3 skills on nullable fields and enum escape values, and the worked readiness item (section 19).

#### Key facts
- A required non-nullable `purchase_order` string on a receipt with no PO yields an invented `"PO-4471"`.
- Fix: `"type": ["string", "null"]`, a description saying null when not printed, and the key kept in `required` (present, possibly null).
- Enum escapes: `["bug", "feature", "docs", "unclear", "other"]` plus a nullable `category_detail` used with unclear or other.
- Field descriptions are instructions: state format, units, what counts, confusable neighbours, and when null is correct.

#### Exam catches
- "Never invent values" in the prompt fails while the schema still demands a value.

#### Snippet
```json
"purchase_order": {"type": ["string", "null"],
  "description": "PO number as printed; null if none is printed."},
"category": {"type": "string", "enum": ["bug", "feature", "docs", "unclear", "other"]},
"category_detail": {"type": ["string", "null"]}
```

#### Remember
Give the model a way to say "not there".

## Format normalisation rules in the prompt {MED} [4.3]
**What it is:** Put conversion rules (dates, money, percentages, units) in the prompt beside the strict schema. A schema sets types, not conversions.
**Used for:** Guide 4.3 skill on inconsistent source formatting.

#### Key facts
- E.g. dates ISO 8601 `YYYY-MM-DD`; money as amount plus currency code; percentages as fractions.
- If the meaning is uncertain, keep the value as printed. A guessed conversion is a semantic error that still passes the schema.
- Contrast: normalising MCP tool results is a `PostToolUse` hook (1.5); normalising extracted document text is a prompt rule (4.3).

#### Exam catches
- Expecting the schema to perform conversions: it checks types, so "five bucks" in a number field needs a prompt rule.

## The validation-retry loop {HIGH} [4.4]
**What it is:** Validate each extraction in code. On failure, send a follow-up containing the original document, the failed extraction and the specific validation error.
**Used for:** Guide 4.4 retry-with-error-feedback.

#### Key facts
- The repair request includes `<document>` (resent; the API is stateless), `<previous_extraction>` and `<validation_error>` naming the field and both values (e.g. `stated_total=150.0, sum(line_items)=145.0`).
- Without the specific error, retries repeat the mistake.
- Loop: extract → check (parse, schema, meaning) → pass → write. If it fails and is fixable within one or two tries → repair; otherwise → human review with the error attached.
- Write nothing downstream until validation passes.

#### Exam catches
- Blind retries ("try again") without the error text.

## When retries cannot help {HIGH} [4.4]
**What it is:** Retries fix format mismatches, misplaced values and arithmetic slips. They cannot conjure information that isn't in the source.
**Used for:** Guide 4.4 skill on identifying ineffective retries.

#### Key facts
- Works: wrong date format, value in the wrong field, structural output errors.
- Doesn't work: information absent from the document, or present only in an external document not provided, or a null that is already correct. Retrying invites invention.
- Action instead: keep null, flag it, or fetch the missing document.

#### Exam catches
- "Retry with a stronger instruction not to leave fields empty" turns an absent value into a fabricated one.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Validation fails on a date format | Retry with document, extraction and the specific error | Retry with "be careful" |
| Required value appears only in an unsent contract | Null or flag; obtain the document | Retry with a stronger instruction |

#### Remember
Retry fixes form, not absence.

## Self-correction fields: calculated_total and conflict_detected {HIGH} [4.4]
**What it is:** Extract a computed value beside the stated one, and a boolean for inconsistent sources, so discrepancies are flagged rather than hidden.
**Used for:** Guide 4.4 skill on self-correction validation flows.

#### Key facts
- Emit `stated_total`, `calculated_total` and `conflict_detected: true` when the document contradicts itself.
- A self-contradicting source is not an extraction error, so no retry resolves it. Keep both values and the flag, and route it to a human.
- Recompute in your own code; Claude's `calculated_total` is a signal, not verified arithmetic.

#### Exam catches
- Retrying a document that contradicts itself never converges; flag it and route to a human.

## detected_pattern: learning from dismissed findings {HIGH} [4.4, 4.1]
**What it is:** Add a `detected_pattern` field naming the code construct that triggered each finding, so developer dismissals can be grouped to find the criterion causing false positives.
**Used for:** Guide 4.4 feedback-loop skill.

#### Key facts
- Finding fields: `file`, `line`, `category`, `severity`, `detected_pattern` (e.g. "try/except swallowing an error"), `rationale`, `suggested_fix`.
- Group dismissals by pattern. Concentration on one construct → that rule flags usually-acceptable code; add a do-not-flag line and an example.
- Verify on held-out cases before re-enabling. Good results on the tuning set aren't evidence.

#### Exam catches
- Free-text rationales can't be grouped; the pattern must name the construct, not the wording.

#### Remember
Name the pattern, count the dismissals, fix that rule.

## The Message Batches API {HIGH} [4.5]
**What it is:** An asynchronous API that runs many independent Messages requests as one cheaper job, with results matched back by `custom_id`.
**Used for:** Guide 4.5 knowledge items.

#### Key facts
- `50%` cost savings; up to a `24`-hour processing window; no guaranteed latency SLA.
- Each request is `{"custom_id": ..., "params": {model, max_tokens, messages}}`. Set `custom_id` to the document's own ID, not a loop counter.
- Results come back in any order; join them on `custom_id`. There is no callback, so poll `processing_status` until `ended`.
- No multi-turn tool calling within a request: you can't run your own tool mid-request and send the result back.
- Fits single-turn work: one forced extraction call, classification, summary, a repair request. Doesn't fit agent loops that need tool results.

#### Exam catches
- "Keep real-time calls because batch results are unordered" is a misconception; `custom_id` handles correlation.

#### Remember
Half price, up to a day, no SLA, no tool round trips, match by custom_id.

## Batch or synchronous? {HIGH} [4.5]
**What it is:** Choose the API by latency requirement: synchronous for anything someone is blocked on, batch for latency-tolerant work.
**Used for:** Guide sample Q11.

#### Key facts
- Synchronous: blocking pre-merge checks, interactive review, anything a user waits for.
- Batch: overnight technical-debt reports, weekly audits, nightly test generation.
- Q11 answer: batch the overnight report only; keep the pre-merge check real-time.

#### Exam catches
- Q11 wrong options: batch both with polling ("often faster" isn't a guarantee); keep both real-time over ordering worries; batch with a real-time timeout fallback (needless complexity).
- "It's cheaper" never justifies batching a blocking check.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Blocking pre-merge check plus overnight report | Batch the report only | Batch both; timeout fallback |

#### Remember
Someone waiting → synchronous.

## SLA cadence and failure handling {HIGH} [4.5]
**What it is:** Calculate how often to submit batches to meet an SLA, and resubmit only failed items, modified where needed.
**Used for:** Guide 4.5 skills on SLA maths and failure handling.

#### Key facts
- Rule: submit at least every (SLA − 24 h). Guide example: 30 h SLA → 4-hour windows. Worst case 4 + 24 = 28 h leaves buffer for retrieval.
- Cadence meets the SLA; it doesn't make any batch finish sooner.
- Failures: identify them by `custom_id` and resubmit only those, with fixes (e.g. chunk documents that exceeded the context limit). 100 documents, 5 too long → chunk and resubmit those 5.
- Refine the prompt on a representative sample synchronously first, covering every document type and layout and the long documents, to maximise first-pass success.
- Validate successes too; write by upserting on `custom_id`.

#### Exam catches
- Re-running the whole batch pays again for the successes; resubmitting oversized documents unchanged fails again.

#### Remember
Cadence = SLA − 24 h. Resubmit only the failures, fixed.

## Field-level confidence for review routing {HIGH} [4.6, 5.5]
**What it is:** Have the model output a confidence score per field, then calibrate per-field thresholds on a labelled validation set before using them to route records to human review.
**Used for:** Guide 4.6 (verification pass with confidence) and 5.5.

#### Key facts
- Per field, not per record: `{"vendor": 0.98, "invoice_date": 0.41}`. A record-level score hides the guessed field.
- Raw self-ratings are unreliable until calibrated. Tune thresholds per field and per document type on labelled data.
- Always review: fields below their threshold, any conflict flag regardless of score, category `unclear`, and records whose retries are exhausted.
- A high score plus a contradictory source still goes to review.

#### Exam catches
- Confidence never lets a record skip validation. Auto-approved records are still audited by stratified sampling (section 18).

#### Heads-up
- Self-reported confidence is unreliable as an escalation trigger or a precision filter (guide Q3, 4.1, 5.2). Field-level confidence calibrated on labelled validation sets is valid for routing human review (4.6, 5.5). The difference is calibration and purpose.

## Multi-pass review: what each pass catches {MED} [4.6]
**What it is:** Local per-file passes and a cross-file integration pass catch different defects. Run the local passes first and feed their findings explicitly into the integration pass.
**Used for:** Guide 4.6 multi-pass architecture (Q12 itself is in section 09).

#### Key facts
- Local pass: one file, every line, local control flow. It catches an off-by-one loop bound.
- Integration pass: local findings plus inter-file interfaces. It catches cents sent where dollars are expected.
- Per-file passes are independent, so they run in parallel. Their findings aren't inherited; pass them in.

#### Exam catches
- Integration-first means reading every file again: the diluted single pass returns.

## Independent review instances {HIGH} [4.6]
**What it is:** A second Claude instance, without the generator's reasoning, catches subtle issues better than self-review instructions or extended thinking.
**Used for:** Guide 4.6 knowledge and skill.

#### Key facts
- Self-review fails because prior reasoning stays in context and is treated as evidence.
- Extended thinking and "critique your work" both reason inside the generator's premise.
- Give the reviewer the code without commentary, plus standards and explicit criteria. Withhold the generating session (resumed or forked) and any author note saying it's fine.

#### Exam catches
- Resuming or forking the generating session for review carries its reasoning over, so it is still self-review.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Generated code passes self-review but has subtle bugs | Independent instance without generator context | Extended thinking; self-critique prompt |

#### Remember
Fresh eyes = fresh context.

## Reconciling reviewers and verification passes {MED} [4.6, 5.5]
**What it is:** Combine several reviewers by union, not majority vote, then optionally run a verification pass that adds a confidence score per finding for calibrated routing.
**Used for:** Consensus-voting distractors (Q12 option D) and the 4.6 verification-pass skill.

#### Key facts
- A majority vote treats silence (often a miss) as disagreement, so it drops real bugs caught only intermittently.
- Union: keep every distinct finding, merge duplicates by issue, keep the higher severity on disagreement, and check single-reviewer findings rather than discarding them.
- Verification pass: confidence plus a short rationale per finding. Calibrated thresholds decide what a human sees first. A low score means more human attention, not deletion.

#### Exam catches
- "Only flag issues found in 2 of 3 runs" suppresses real bugs.

# 06 · Context Management & Reliability (15%)
> Domains: D5 · Tasks: 1.1, 1.5, 1.7, 2.2, 5.1, 5.2, 5.3, 5.4, 5.5, 5.6

## Stateless requests and the messages array {HIGH} [5.1, 1.1, 1.7]
**What it is:** The Messages API stores nothing between calls. Your code holds the conversation and resends the whole `messages` list, plus the `system` prompt, on every request.
**Used for:** Explaining "Claude forgot" bugs and every context-management decision in D5.

#### Key facts
- Endpoint `POST /v1/messages`. Required: `model` (no default), `max_tokens`, `messages` (oldest first, user and assistant alternating). Optional: `system`, a top-level field.
- There is no session ID and no server-side memory. Turn 1 sends 1 message, turn 2 sends 3, turn 3 sends 5.
- Your code must append Claude's reply itself, or the reply is gone from the next request.
- Persistent rules belong in `system`, which you resend every call, not in an early assistant message.
- Cost and latency grow with history length, and resent history counts toward the finite context window every call.
- Prompt caching reuses a stable prefix to cut cost. It gives Claude no memory (beyond that, caching is out of scope).
- Claude Code and the Agent SDK only look stateful: they save the transcript to disk and resend it. Resuming a session also resends its saved tool results, which may be stale by then (guide 1.7).
- Guide 5.1: pass the complete conversation history in each request to keep coherence.

#### Exam catches
- An option that "enables the session memory setting" or "passes the session ID" to the raw API describes something that does not exist.
- A bigger context window does not help if your code never resent the earlier turns.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Follow-up reply ignores earlier turns | Resend the full history every request | Look for an API memory setting; restate everything in prose |
| Instruction given early is drifting | Keep it in the `system` field, resent each call | Put it in a first assistant message |
| Resumed session reasons from outdated file contents | Saved tool results are stale; tell it what changed or start fresh with a summary | Assume the API re-read the files |

#### Snippet
```python
messages.append({"role": "user", "content": question})
r = client.messages.create(model=MODEL, max_tokens=1024,
                           system=RULES, messages=messages)
messages.append({"role": "assistant", "content": r.content})  # or it is lost
```

#### Remember
The API remembers nothing; your code resends everything.

## Why summaries lose facts {HIGH} [5.1]
**What it is:** Context is finite, stateless, position-sensitive and paid for on every request. Progressive summarisation keeps topics but blurs values.
**Used for:** Guide 5.1 knowledge on summarisation risk and lost in the middle.

#### Key facts
- "15% goodwill discount agreed" becomes "promotional pricing discussed"; "$89.99 taken twice" becomes "disputed a charge". Repeated summaries compound the loss.
- Lost in the middle: start and end of long inputs are used reliably; the middle may be missed. This is attention, not capacity.
- Tool results accumulate and consume tokens out of proportion to their relevance (40+ fields per order lookup when ~5 matter).

#### Exam catches
- A bigger context window doesn't fix lost in the middle or summary loss.

## The case facts block {HIGH} [5.1]
**What it is:** A persistent block of transactional facts (IDs, amounts, dates, statuses, stated expectations) included in every prompt, outside the summarised history.
**Used for:** Guide 5.1 skills on persistent case facts and per-issue structured layers.

#### Key facts
- Lives in `system` (or the first message) as `=== CASE FACTS ===`, with one record per unresolved issue. It is never summarised, and code updates it when a tool result or customer statement changes a fact.
- `messages` = a summary of older turns plus recent turns verbatim.
- It's short, so resending is cheap. "Keep the numbers" instructions to the summariser can still fail.
- If a post-compaction answer disagrees with the block, trust the block.

#### Exam catches
- Asking the summariser to "keep the numbers" only delays the loss; summarising later still blurs them.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Long support chat loses amounts and order numbers | Case facts block outside summarised history | Better summary prompt; bigger window |

#### Remember
Facts in a block; chat in the summary.

## Trimming tool outputs {HIGH} [5.1, 1.5]
**What it is:** Keep only the relevant fields of verbose tool results before they enter context, ideally in a `PostToolUse` hook.
**Used for:** Guide 5.1 trimming skill.

#### Key facts
- Keep e.g. 5 of 40+ order fields: `order_id`, `status`, `total`, `items`, `return_eligible`.
- Dropped fields cost no tokens and can't distract. An "ignore extra fields" instruction still pays for them on every later turn.

#### Exam catches
- Trimming after the result entered history is too late; it is resent every turn.

## Position-aware ordering {HIGH} [5.1]
**What it is:** Put a key-findings summary at the start of aggregated inputs, and organise the details under explicit section headers.
**Used for:** Guide 5.1 skill mitigating position effects.

#### Key facts
- Layout: `[KEY FINDINGS]` → `[DETAILED RESULTS]` with `=== auth.ts ===`-style headers → `[ACTION ITEMS]`.
- It is free (no extra tokens). Sending sources one at a time doesn't help, because the combined input has the same middle.
- Docs tip: long documents near the top, the question at the end.

#### Exam catches
- Sending sources one at a time or reordering randomly doesn't help; the combined input still has a middle.

## Upstream agents return structured facts {HIGH} [5.1]
**What it is:** When downstream agents have limited context, change the upstream agents to return key facts, citations and relevance scores, with metadata such as dates, source locations and method, instead of verbose content and reasoning chains.
**Used for:** Guide 5.1 skills on subagent metadata and output shape.

#### Key facts
- Return: key facts, citations with excerpts, source location, publication date, method, relevance score.
- Don't return: full pages, reasoning chains, discarded candidates. Raw dumps refill the window delegation was meant to protect.

#### Exam catches
- Adding a summarising middle agent adds another lossy pass. Fix the source.

## Escalation triggers {HIGH} [5.2]
**What it is:** Escalate when the customer asks for a human, when policy has an exception or gap, or when no meaningful progress is possible. Otherwise, resolve.
**Used for:** Scenario 1 escalation items.

#### Key facts
- Valid triggers (guide 5.2): an explicit request for a human; a policy exception or gap (not merely a complex case); inability to make progress.
- Policy silent example: competitor price matching when policy covers only own-site adjustments → escalate. Inventing a rule is under-escalation.
- Covered example: a damaged item with photo evidence under a replacement policy → resolve. Escalating it is over-escalation.
- Tone isn't complexity: angry + covered → resolve; polite + uncovered → escalate.

#### Exam catches
- Complexity alone and frustration alone are not triggers.

## Fixing escalation calibration {HIGH} [5.2]
**What it is:** When an agent escalates easy cases and handles hard ones, add explicit escalation criteria with few-shot examples to the system prompt.
**Used for:** Guide sample Q3.

#### Key facts
- Q3: 55% first-contact resolution vs an 80% target. The agent escalates photo-evidence replacements but tries policy exceptions itself.
- Answer: explicit criteria plus few-shot examples showing escalate vs resolve. This is the proportionate first response.
- Choose examples at the ambiguous boundary, including one over- and one under-escalated case.

#### Exam catches
- Q3 wrong options: self-reported confidence 1–10 (poorly calibrated; already confident on the hard cases); a trained classifier (needs labelled data and ML infrastructure before prompts were tried); sentiment analysis (sentiment doesn't track complexity).

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Agent escalates easy cases and keeps hard ones | Explicit criteria plus few-shot in the system prompt | Confidence threshold; classifier; sentiment |

#### Remember
Calibrate escalation with criteria and examples, not scores or moods.

## Explicit requests vs frustration {HIGH} [5.2]
**What it is:** An explicit request for a human is honoured immediately. Frustration alone gets acknowledgement and an offered fix, with escalation only if the customer repeats the request.
**Used for:** Guide 5.2 skills.

#### Key facts
- "I want to speak to a manager" → `escalate_to_human` that turn, without investigating first.
- "This is outrageous" about a fixable issue → acknowledge, offer the resolution; escalate if they then ask for a person.

#### Exam catches
- "Let me check your order first" after an explicit request is wrong, however helpful it seems.

## Multiple matches: ask for an identifier {HIGH} [5.2]
**What it is:** When a lookup returns several matching customers, ask for an additional identifier rather than choosing by heuristic.
**Used for:** Guide 5.2 skill on ambiguity resolution.

#### Key facts
- `C-8841 J. Alvarez`, `C-9107 J. Alvarez`, `C-9312 Jo Alvarez` → ask for an email or order number. One extra turn beats refunding the wrong account.
- Ask for the one identifier that unblocks the next action. Ask when the customer holds the fact; escalate when nobody present can decide (policy gap).

#### Exam catches
- Wrong: the most recent order, the closest name, a "best match" ranking, or a confidence threshold.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| get_customer returns three similar names | Ask for an additional identifier | Pick most recent or best match |

## Local recovery and structured error propagation {HIGH} [5.3, 2.2]
**What it is:** Settle each failure where its type is known. Subagents retry transient failures locally and pass only unresolved failures up, with structured context the coordinator can act on.
**Used for:** Guide sample Q8 and all of task 5.3.

#### Key facts
- Layers: the tool knows the failure type and retries a timeout once or twice. The subagent settles what its task can. The coordinator decides: retry, reroute or proceed.
- Retry only transient failures (timeouts, brief outages), with backoff and a small limit. Never retry validation, business or permission errors.
- Structured error context (guide 5.3): failure type (is a retry worthwhile?), attempted query (what to change?), partial results (what is usable?), alternative approaches (what else could work?). Some sources add coverage impact (which gap to annotate).
- What it enables: retry with a modified query, try an alternative source, or proceed with partial results and an annotated gap.
- The synthesis output carries coverage annotations: which findings are well supported and which areas have gaps because sources were unavailable.

#### Exam catches
- Q8 wrong options: retry with backoff, then a generic "search unavailable" status (hides the query and partial results); catch the timeout and return empty success (suppression); propagate to a top-level handler that kills the workflow (over-reaction).
- Both silent suppression and terminate-everything are named anti-patterns (guide 5.3).

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Web search subagent times out | Return failure type, attempted query, partial results, alternatives | Generic status; empty success; abort all |
| Same call failed with the same arguments twice | Stop and report what was attempted | Retry again |
| A source is unreachable for one section | Proceed with partial results and annotate the coverage gap | Silently omit the section |

#### Snippet
```json
{"status": "partial_failure", "failure_type": "timeout",
 "attempted_query": "AI in music production",
 "partial_results": [{"title": "Music generation report", "relevance": 0.8}],
 "alternative_approaches": ["narrower query", "alternative source"],
 "coverage_impact": "music production not covered"}
```

#### Remember
Recover locally; report up what you tried, what you got, and what else could work.

## Scratchpad files {HIGH} [5.4]
**What it is:** A file where the agent records key findings (exact paths, names, counts, limits) and re-reads them for later questions, surviving compaction and session ends.
**Used for:** Guide 5.4 scratchpad skill.

#### Key facts
- E.g. `INVESTIGATION-SCRATCHPAD.md`: "`PaymentProcessor` in `src/payments/processor.ts`; `refund()` has 3 callers; gateway limit 100 req/min".
- New sessions and subagents start from it instead of rediscovering.
- A finding from this run goes in the scratchpad; a rule for every run goes in CLAUDE.md.

#### Exam catches
- Relying on the model's memory of early findings after hours of exploration; persist them to a file.

## Directed /compact {HIGH} [5.4]
**What it is:** `/compact` summarises the conversation to free context. Text after the command says what the summary must keep.
**Used for:** Guide 5.4 skill on extended exploration sessions.

#### Key facts
- Name what to keep: decisions and reasons, identifiers (order numbers, file paths, class names), constraints, open questions. Safe to drop: stale exploration output, dead ends.
- Run a directed compaction before auto-compaction kicks in near the limit.
- Persistent rules belong in CLAUDE.md, which is re-read after compaction; rules given only in conversation can be lost.

#### Exam catches
- A bare `/compact` and hope is the unfocused trap.

#### Heads-up
- One pattern also re-injects state with a `SessionStart` hook using the `compact` matcher. That is product detail the guide does not test.

## Context degradation in large codebase exploration {HIGH} [5.4]
**What it is:** In long sessions the model drifts from specific findings to generic answers. Counter it by delegating questions to subagents, summarising phases, and re-reading the scratchpad.
**Used for:** Guide 5.4 knowledge and skills.

#### Key facts
- Symptoms (guide 5.4): inconsistent answers, references to "typical patterns" instead of the specific classes found earlier, repeated searches.
- Spawn subagents for specific questions ("find all test files", "trace refund flow dependencies") while the main agent keeps high-level coordination.
- Summarise each phase before spawning subagents for the next, and inject the summary into their initial context.
- Repairs, cheapest first: re-read the scratchpad; inject the phase summary; start a new session seeded with key findings.

#### Exam catches
- A larger context window delays the drift but doesn't prevent it.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Agent starts citing "typical patterns" after hours of exploration | Scratchpad plus subagent delegation; re-read findings | Bigger context model; keep going |

## Crash recovery with state manifests {HIGH} [5.4, 1.7]
**What it is:** Each agent exports its state to a known location, and the coordinator loads a manifest on restart and injects saved state into resumed agents' prompts.
**Used for:** Guide 5.4 crash-recovery skill.

#### Key facts
- Agent state (e.g. `agent-state/web-search.json`): status, queries run, key findings, coverage and gaps.
- Manifest (`agent-state/manifest.json`): one status per agent (`completed`, `in_progress`, `not_started`). The coordinator reads it first, skips completed agents, and briefs the others with their saved state.
- Scratchpad = what was found (notes); manifest = what's finished (structured).

#### Exam catches
- Restarting every agent from scratch after a crash wastes completed work.

## Aggregate accuracy and stratified sampling {HIGH} [5.5]
**What it is:** High overall accuracy can hide a failing segment. Validate by document type and field, and keep auditing high-confidence extractions with stratified random sampling.
**Used for:** Guide 5.5 knowledge and skills.

#### Key facts
- Example: overall 97%, but a new vendor template (3% of volume) is at 60%.
- Analyse accuracy per document type and per field before reducing human review.
- Stratified random sampling of high-confidence, auto-approved extractions measures hidden error rates and catches novel error patterns. Stratify so small segments get enough samples; simple random sampling barely includes them.

#### Exam catches
- Cutting review because the aggregate looks high; sampling only the low-confidence queue (it's already reviewed).

#### Remember
97% overall can hide a 60% segment.

## Calibrated thresholds and review routing {HIGH} [5.5]
**What it is:** Use field-level confidence only after calibrating thresholds on a labelled validation set, and route low-confidence or contradictory extractions to humans by the cost of an error.
**Used for:** Guide 5.5 skills on calibration and prioritising limited reviewer capacity.

#### Key facts
- Calibrated means: on labelled data, fields scored 0.9 were right about 9 times in 10 for that field and document type. A raw 0.9 has nothing behind it.
- Contradictions outrank scores: total ≠ computed, or table vs text disagreement → review even at 0.96.
- Order the review queue by cost of error, and reserve reviewer capacity for the audit sample.

#### Exam catches
- Treating a raw 0.9 as a 90% probability, or letting a high score skip review of a self-contradicting document.

## Claim-source mappings {HIGH} [5.6]
**What it is:** Subagents output each claim with its source fields (URL or document name, excerpt, dates, method), and synthesis must preserve and merge them.
**Used for:** Guide 5.6 provenance items.

#### Key facts
- Fields: `claim`, `source_name`, `source_url`, `excerpt`, `publication_date`, `collection_period`, `methodology`.
- Prose citations erode through summarisation ("$3.2B (vendor survey)" becomes "$3.2B"). Separate fields survive a summariser rewriting the claim.
- The same claim from two subagents merges into one claim with two sources.

#### Exam catches
- Stripping URLs during intermediate summarisation loses attribution for good.

## Conflicting sources and temporal data {HIGH} [5.6]
**What it is:** When credible sources disagree, keep both values with attribution and a conflict flag, and require dates so differences in time aren't mistaken for contradictions.
**Used for:** Guide 5.6 conflict and temporal skills.

#### Key facts
- Analysis agents finish their work with conflicting values included and annotated. The coordinator reconciles before synthesis.
- Compare collection periods, populations, definitions and methods, not just publication dates.
- Shape: `"values": [{"value": "12%", "source": ...}, {"value": "8%", "source": ...}], "conflict_detected": true`.

#### Exam catches
- Wrong: picking the more credible source; averaging (a figure nobody reported); passing both without a flag; stopping analysis to escalate.

#### Scenarios → best answer
| If the question says… | Best answer | Wrong answers to avoid |
|---|---|---|
| Two credible sources give different statistics | Keep both, attributed and flagged; coordinator reconciles | Pick one; average |
| Figures differ, possibly due to time | Require publication and collection dates | Treat as contradiction |

## Report structure: established, contested, gaps {HIGH} [5.6, 5.3]
**What it is:** Reports separate well-established findings from contested ones, annotate coverage gaps, and render each content type in its natural format.
**Used for:** Guide 5.6 report skills and 5.3 coverage annotations.

#### Key facts
- Sections: Well established / Contested (both values, sources, methods) / Coverage gaps (the unreachable source and the attempts made).
- Formats: financial data → tables; news → prose; technical findings → structured lists. Not one uniform format.
- Synthesis adds no evidence: merging two unsourced findings yields one unsourced finding.

#### Exam catches
- Writing a section from partial results without saying a source failed hides the gap.

# Quick review: decision rules

**D1 Agentic Architecture & Orchestration**
- Loop control → continue on `stop_reason == "tool_use"`, stop on `"end_turn"` (not text checks, "DONE" parsing or a turn cap).
- Long tasks cut off by an iteration cap → terminate on `stop_reason`, keep the cap only as a safety net (not "raise the cap").
- Tool ran but Claude ignored it → check that a `tool_result` with the matching `tool_use_id` was appended (not re-prompting).
- Required step skipped some of the time (verify before refund) → programmatic prerequisite gate (not a stronger prompt, few-shot or routing classifier).
- Refunds above a threshold need a human → `PreToolUse` deny with a reason that redirects to `escalate_to_human` (not a prompt rule or post-hoc audit).
- Mixed timestamp or status formats from tools → `PostToolUse` normalisation hook (not prompt instructions).
- Need to block an action → `PreToolUse` (not `PostToolUse`, which runs after the tool).
- Coordinator can't spawn subagents → add `"Task"` to its `allowedTools`.
- Subagent lacks earlier findings → put complete findings, with metadata, in its Task prompt (not "shared memory" or inheritance).
- Independent subtasks → several Task calls in one coordinator response (not one per turn).
- All subagents succeed but topics are missing → widen the coordinator's decomposition (not retuning search or synthesis).
- Duplicate findings across subagents → partition by subtopic or source type in the briefs (not deduping later).
- Simple query runs the whole pipeline → coordinator selects subagents by complexity.
- Coordinator prompt → goals plus quality criteria (not a step-by-step call list).
- Subagent B needs subagent A's output → route through the coordinator (not A-to-B directly).
- Escalating mid-process → structured handoff: customer ID, root cause, amount, recommended action (not prose or the transcript).
- Multi-concern message → split, investigate in parallel with shared facts, send one unified reply.
- Predictable multi-aspect work → prompt chaining; open-ended investigation → dynamic decomposition.
- Many-file review inconsistent → per-file passes plus a cross-file integration pass (not a bigger window, smaller PRs or voting).
- Open-ended legacy-test task → map structure, prioritise high-impact areas, adapt the plan.
- Prior context mostly valid → `--resume <name>` and list the changed files; tool results stale → fresh session plus structured summary.
- Compare two approaches from one analysis → `fork_session` per branch (not resuming twice).

**D2 Tool Design & MCP Integration**
- Wrong tool chosen, minimal descriptions → expand descriptions with inputs, examples, edge cases, boundaries (not few-shot, router or consolidation first).
- Two tools with near-identical descriptions → rename one to its real domain and rewrite both.
- Clear descriptions but a prompt keyword pulls a tool → rewrite the system-prompt instruction.
- One tool doing several jobs → split into purpose-specific tools with defined I/O.
- Agent has 18 tools → cut to the 4–5 its role needs.
- Synthesis needs frequent simple fact checks → scoped `verify_fact`; complex ones via the coordinator (not all search tools).
- Generic tool misused outside its role → constrained tool (`load_document` instead of `fetch_url`).
- Agent can't choose a recovery → structured error: `errorCategory`, `isRetryable`, a readable message.
- Policy violation → business error with `isRetryable: false` plus a customer-friendly explanation (no retries).
- Timeout vs no matches → `isError: true` with metadata vs a successful empty result.
- Team MCP server with a secret → `.mcp.json` with `${VAR}` (not a hard-coded token).
- Personal or experimental server → `~/.claude.json` user scope.
- Agent greps instead of using the MCP tool → improve the MCP tool's description (not disabling Grep).
- Agent wastes calls discovering what exists → expose the catalog as an MCP resource.
- Standard integration such as Jira → adopt the community server (not a custom one).
- Find files by name → Glob; search contents → Grep; Edit anchor not unique → Read then Write.
- Guarantee a tool call, type unknown → `tool_choice: any`; a specific step first → forced tool, then `auto`.

**D3 Claude Code Configuration & Workflows**
- Teammate doesn't get the rules → move them from `~/.claude/CLAUDE.md` to the committed project CLAUDE.md; check with `/memory`.
- Conventions for a file type across folders → `.claude/rules/` with `paths` globs (not subdirectory CLAUDE.md or skills).
- Huge CLAUDE.md, hard to maintain → `.claude/rules/` topic files or `@` imports (expect no token saving).
- Team slash command → `.claude/commands/` (not `~/.claude/commands/`, CLAUDE.md or config.json).
- Verbose or exploratory skill → `context: fork`.
- Skill must not write or delete → `allowed-tools` restricted (guide framing).
- Skill needs a parameter → `argument-hint`.
- Personal tweak to a team skill → `~/.claude/skills/` under a different name.
- Every-task standard → CLAUDE.md; one-task workflow → skill; never-skip rule → hook.
- Architectural, multi-file or multi-approach task → plan mode; single clear fix → direct execution.
- Verbose discovery phase → Explore subagent.
- Prose misread → 2–3 concrete input/output examples; unfamiliar domain → interview pattern first.
- Interacting bugs → one detailed message; independent bugs → one at a time.
- CI hangs → `-p` (not `CLAUDE_HEADLESS` or `--batch`).
- CI must post inline comments → `--output-format json --json-schema`.
- Reviewing generated code → independent fresh instance (not `--resume` of the generator).
- Re-review after new commits → include prior findings; report only new or unaddressed issues.
- Generated tests duplicate the suite → include existing test files plus CLAUDE.md standards.

**D4 Prompt Engineering & Structured Output**
- False positives → explicit report and skip criteria (not "be conservative" or confidence filters).
- Inconsistent severities → define each level with a code example.
- One noisy category kills trust → temporarily disable it and fix it offline.
- Inconsistent format despite instructions → 2–4 few-shot examples of the full output.
- Ambiguous cases → examples with the reasoning for each choice.
- Need guaranteed structure → tool_use with a JSON schema (not "return JSON" prompts).
- Model fabricates missing values → nullable fields; `unclear` and `other` plus detail.
- Totals don't sum → validate in code and retry with the document, failed output and specific error.
- Value absent from the source → null or flag; don't retry.
- Track false-positive causes → `detected_pattern` on each finding.
- Overnight or weekly work → Message Batches API; blocking pre-merge → synchronous.
- 30 h SLA with 24 h batches → submit at least every 4–6 h (guide: 4 h).
- Batch failures → resubmit only failed `custom_id`s, modified (e.g. chunked).

**D5 Context Management & Reliability**
- Lost amounts or dates in long chats → case facts block outside summarised history.
- Verbose tool output → trim to relevant fields before it enters context.
- Findings in the middle missed → key findings first, then sectioned details.
- Long exploration degrading → scratchpad file, subagents, directed `/compact`.
- Crash mid-run → per-agent state exports plus a coordinator manifest.
- Customer asks for a human → escalate immediately, no investigation first.
- Policy silent on the request → escalate; covered but complex → resolve.
- Frustrated but fixable → acknowledge and offer the fix; escalate if they repeat the request.
- Several matching customers → ask for another identifier.
- 97% overall accuracy → check by document type and field before automating; stratified sampling of high-confidence records.
- Confidence for routing → calibrate field-level thresholds on a labelled set (raw self-rating is not a trigger).
- Conflicting sources → keep both, attributed, flagged; coordinator reconciles.
- Subagent failure → local retry for transient errors, then structured context up (never empty success or abort all).

# Quick review: commonly confused pairs

| Pair | Use the first when… | Use the second when… |
|---|---|---|
| Grep vs Glob | Searching file contents: callers, error strings, imports | Matching file paths or names like `**/*.test.tsx` |
| Edit vs Read + Write | The anchor text occurs exactly once | Edit fails because the anchor is not unique |
| `.mcp.json` vs `~/.claude.json` | Shared team server, committed, secrets via `${VAR}` | Personal or experimental server across your projects |
| Project vs user scope (commands, skills, CLAUDE.md) | Everyone must get it on clone or pull | Only you should have it |
| CLAUDE.md vs `.claude/rules/` with paths | Universal standards for every task | Conventions tied to file types anywhere in the tree |
| CLAUDE.md vs skill | Always-loaded standards | On-demand, task-specific workflow |
| Skill vs command | Procedure with frontmatter, supporting files, fork | Simple shared prompt template, `/name` |
| Subdirectory CLAUDE.md vs path rule | Convention belongs to one directory subtree | Convention spans many directories |
| tool_choice auto vs any | A text reply is acceptable | A tool call is required but Claude picks which |
| tool_choice any vs forced | Several schemas, document type unknown | One specific tool must run first |
| Hook vs prompt instruction | Rule must hold every run | Judgement, tone or soft preference |
| PreToolUse vs PostToolUse | Block, allow or rewrite the call | Normalise or trim the result |
| Forced tool_choice vs prerequisite gate | One request needs one tool | Order must hold across the conversation |
| --resume vs fork_session | Continue one line of work, context still valid | Explore two approaches from one baseline |
| Resume vs fresh session with summary | Prior tool results mostly valid | Prior tool results are stale |
| Plan mode vs direct execution | Architecture, many files, several approaches | Small well-scoped fix |
| Explore subagent vs /compact | Verbose discovery is foreseeable | Discovery already filled the main context |
| Prompt chaining vs dynamic decomposition | Steps known up front | Next step depends on findings |
| Batch vs synchronous | Latency-tolerant overnight or weekly work | Someone is blocked waiting |
| Self-review vs independent instance | Never for catching subtle issues | Reviewing generated code or output |
| Retry with error feedback vs no retry | Format or structural errors, value on the page | Information absent from the source |
| Transient vs validation error | Timeout or outage: retry with backoff | Bad input: fix arguments first |
| Business vs permission error | Policy blocks it: explain, offer an alternative | Access denied: escalate |
| Access failure vs valid empty result | Query never ran: flag and decide on retry | Query ran, no matches: report as a finding |
| Escalate vs resolve | Human requested, policy gap, no progress | Policy covers it, tools can finish it |
| Ask vs escalate | Customer holds the missing fact | Nobody present can decide policy |
| Required vs nullable field | Value always exists in the source | Value may be absent; null prevents fabrication |
| Few-shot vs more instructions | Output inconsistent despite clear instructions | Criteria themselves are missing |
| Few-shot vs better tool descriptions | Well-described tools still overlap on edge cases | Descriptions are minimal |
| Case facts block vs scratchpad | Transactional facts in a support conversation | Findings during long codebase exploration |
| Scratchpad vs manifest | Free-form notes on what was found | Structured status of what is finished |
| MCP resources vs tools | Catalog the app injects up front | Action or fetch decided by Claude |
| context: fork vs fork_session | Isolate a skill's verbose run | Branch a session's history |
| Raw vs calibrated confidence | Never as a trigger or filter | Routing human review after labelled calibration |
| Union vs majority vote | Combining reviewers' findings | Never for bug detection |

# Quick review: numbers, flags and paths

| Item | Value | Note |
|---|---|---|
| Exam length | 60 items, 120 min | 4 of 6 scenarios |
| Passing score | 720 scaled | Scale 100–1,000 |
| Domain weights | 27 / 18 / 20 / 20 / 15 | D1 to D5 |
| Loop stop reasons | `tool_use`, `end_turn` | Also `max_tokens` means truncated |
| tool_choice values | `auto`, `any`, `{"type": "tool", "name": ...}` | `auto` is the default with tools |
| Tool result block | `type`, `tool_use_id`, `content`, `is_error` | All results in one user message |
| MCP error flag | `isError: true` | Spec field; Messages API uses `is_error` |
| Guide error metadata | `errorCategory`, `isRetryable` | Business violations: `retriable: false` |
| Subagent spawn tool | Task | Coordinator `allowedTools` must include it |
| AgentDefinition fields | `description`, `prompt`, `tools`, `model` | Description and prompt required |
| Session flags | `--resume <name>`, `--continue`, `fork_session` | CLI fork flag: `--fork-session` |
| Hook events | `PreToolUse`, `PostToolUse` | Deny via `permissionDecision: "deny"` |
| PostToolUse rewrite | `updatedToolOutput` | Cannot block the call |
| Tools per agent | 4–5, not 18 | Guide 2.3 |
| Refund gate | Over $500 to a human | Guide 1.5 example |
| Skipped verification | 12% of cases | Guide Q1 |
| First-contact resolution | 55% vs 80% target | Guide Q3 |
| verify_fact split | 85% simple, 15% complex | Guide Q9 |
| Project MCP config | `.mcp.json` | Committed; `${VAR}`, `${VAR:-default}` |
| User MCP config | `~/.claude.json` | Personal; docs add default local scope |
| MCP tool names | `mcp__<server>__<tool>` | Middle part is your config key |
| User memory | `~/.claude/CLAUDE.md` | Not shared |
| Project memory | `CLAUDE.md` or `.claude/CLAUDE.md` | Shared via version control |
| Rules directory | `.claude/rules/*.md` | `paths:` frontmatter globs |
| Import syntax | `@path/to/file.md` | Relative to the importing file |
| Project commands | `.claude/commands/` | User: `~/.claude/commands/` |
| Skills | `.claude/skills/<name>/SKILL.md` | Personal: `~/.claude/skills/` |
| Skill frontmatter | `context: fork`, `allowed-tools`, `argument-hint` | Plus `name`, `description` |
| Memory check | `/memory` | Shows loaded memory files |
| Context relief | `/compact [focus]` | Add what to keep |
| Non-interactive CLI | `-p` / `--print` | Fixes CI hangs |
| Structured CLI output | `--output-format json --json-schema` | Read `structured_output` |
| Non-existent options | `CLAUDE_HEADLESS`, `--batch`, `.claude/config.json` | Guide Q4 and Q10 distractors |
| Plan mode thresholds | 45+ file migration | Guide 3.4 example |
| Few-shot count | 2–4 examples | I/O examples 2–3 (guide 3.5) |
| Batches cost | 50% savings | Up to 24 h, no SLA |
| Batch correlation | `custom_id` | Results in any order |
| Batch cadence | Submit every 4 h for a 30 h SLA | Rule: at most SLA − 24 h |
| Order lookup bloat | 40+ fields, ~5 relevant | Trim before context |
| Masked accuracy | 97% aggregate | Check by type and field |
| Large PR example | 14 files | Guide Q12 |

# Quick review: wrong-answer patterns

- Over-engineering before a cheap root-cause fix: routing layers, trained classifiers or tool consolidation before expanding descriptions or adding criteria (Q2, Q3).
- Prompt-only enforcement for hard rules: capitals, repetition or few-shot when money, law or safety needs a guarantee (Q1).
- Self-reported confidence or sentiment as an escalation trigger: poorly calibrated, and mood is not complexity (Q3).
- Bigger model or larger context window for an attention problem: dilution and lost in the middle remain (Q12).
- Consensus voting across runs: drops real bugs found only intermittently (Q12).
- Generic error messages ("Operation failed", "search unavailable"): hide the information recovery needs (Q8).
- Swallowing errors as empty success: produces confident, complete-looking wrong answers (Q8).
- Killing the whole workflow on one failure: recovery or partial results were possible (Q8).
- Giving every agent every tool: degrades selection and invites cross-role misuse (Q9).
- Iteration caps, "DONE" parsing or text-present checks as the loop's stop signal (1.1).
- Non-existent flags and files: `CLAUDE_HEADLESS`, `--batch`, a `.claude/config.json` commands array (Q4, Q10).
- Shifting the burden to developers: "make PRs smaller", "ask each teammate to copy the rule" (Q12, 3.1).
- Blaming downstream agents when logs show the coordinator's scope was wrong (Q7).
- Batching blocking work because it's cheaper, or adding timeout fallbacks (Q11).
- Retrying when the information isn't in the source, or retrying business and permission errors.
- Required non-nullable fields for data documents may lack: guarantees fabrication.
- Restricting tool availability to enforce call order: availability isn't sequence (Q1 D).
- Same-session self-review or extended thinking instead of an independent reviewer.
- Disabling a built-in (Grep) instead of improving the competing tool's description.
- Picking one value from conflicting sources, or averaging them, instead of annotating both.

# Scenario playbooks

## Customer Support Resolution Agent {HIGH} [1.4, 1.5, 2.1, 2.2, 5.1, 5.2]
**What it tests:** Enforcement vs guidance, tool selection, error handling, escalation and context retention, with `get_customer`, `lookup_order`, `process_refund` and `escalate_to_human`.

#### Key facts
- Identity before money: a `PreToolUse` gate blocks `lookup_order` and `process_refund` until `get_customer` returns a verified ID.
- Refunds over $500 → `PreToolUse` deny that redirects to `escalate_to_human`.
- Misrouting between `get_customer` and `lookup_order` → expand both descriptions first.
- Escalation calibration → explicit criteria plus few-shot in the system prompt.
- Explicit human request → escalate immediately; multiple matches → ask for an identifier.
- Policy errors → business category, `isRetryable: false`, customer-friendly message.
- Long chats → case facts block plus trimmed tool outputs; handoff as a structured summary.

#### Exam catches
- Confidence scores, sentiment analysis and classifiers as escalation fixes.
- Stronger prompts or few-shot for identity verification.
- Investigating before honouring "get me a manager".

## Code Generation with Claude Code {HIGH} [3.1, 3.2, 3.3, 3.4, 3.5, 5.4]
**What it tests:** Team configuration, commands and skills, path rules, plan mode, and iterative refinement.

#### Key facts
- Team command → `.claude/commands/`, committed.
- File-type conventions across folders → `.claude/rules/` with `paths` globs.
- Teammate not getting rules → user vs project CLAUDE.md; verify with `/memory`.
- Microservice restructuring or a 45+ file migration → plan mode; single clear bug → direct.
- Verbose skills → `context: fork`; verbose discovery → Explore subagent.
- Inconsistent transformations → 2–3 I/O examples; unfamiliar domain → interview pattern.

#### Exam catches
- `.claude/config.json`, skills for automatic conventions, "start direct and switch later", subdirectory CLAUDE.md for spread-out files.

## Multi-Agent Research System {HIGH} [1.2, 1.3, 2.3, 5.3, 5.6]
**What it tests:** Coordinator design, context passing, tool scoping, error propagation and provenance.

#### Key facts
- Missing topics with all agents succeeding → the coordinator's decomposition is too narrow.
- Synthesis lacks findings → pass them in the Task prompt with claim-source metadata.
- Parallel work → several Task calls in one response; `"Task"` in `allowedTools`.
- Frequent simple checks → scoped `verify_fact`; complex ones via the coordinator.
- Timeouts → structured error context (type, query, partial results, alternatives) and coverage annotations.
- Conflicting statistics → keep both with sources and dates; coordinator reconciles.

#### Exam catches
- Blaming search or synthesis; giving synthesis all search tools; empty-success suppression; averaging conflicts.

## Developer Productivity with Claude {HIGH} [2.4, 2.5, 1.3, 3.4, 5.4]
**What it tests:** Built-in tool selection, MCP integration and exploration of large codebases.

#### Key facts
- Contents → Grep; file names → Glob; non-unique Edit → Read plus Write.
- Explore incrementally from entry points; trace wrappers by listing exported names and grepping each.
- Shared server → `.mcp.json` with `${VAR}`; personal → `~/.claude.json`; both load together.
- MCP tool ignored for Grep → better MCP description; catalogs → MCP resources.
- Long sessions → scratchpads, subagents for specific questions, `/compact`.

#### Exam catches
- Reading the whole repo first; disabling Grep; custom servers for Jira.

## Claude Code for Continuous Integration {HIGH} [3.6, 4.1, 4.2, 4.5, 4.6]
**What it tests:** Headless runs, structured output, review precision and review architecture.

#### Key facts
- Hanging job → `-p`. Inline comments → `--output-format json --json-schema`.
- Context from CLAUDE.md: review criteria, testing standards, fixtures.
- Independent review instance; re-runs get prior findings and report only new or open issues.
- Test generation gets the existing tests to avoid duplicates.
- False positives → explicit criteria and temporarily disabled noisy categories.
- Large PRs → per-file plus integration passes. Pre-merge stays synchronous; nightly jobs batch.

#### Exam catches
- `CLAUDE_HEADLESS`, `--batch`, "be conservative", consensus voting, bigger context, batching blocking checks.

## Structured Data Extraction {HIGH} [4.2, 4.3, 4.4, 4.5, 5.5]
**What it tests:** Schemas, tool_choice, validation-retry, batching and human review.

#### Key facts
- Reliable structure → extraction tool with a JSON schema; `any` for unknown document types.
- Absent data → nullable fields; ambiguous → `unclear`; open categories → `other` plus detail.
- Semantic errors → code validation, retry with document, failed output and specific error.
- Absent information → null or flag, no retries; `calculated_total` and `conflict_detected` for contradictions.
- Varied layouts → one few-shot example per layout.
- Batches → `custom_id`, resubmit only failures, sample-test the prompt first.
- Review → calibrated field-level confidence, per-type accuracy, stratified sampling.

#### Exam catches
- Required non-nullable fields, "never invent" prompts, retrying absent data, trusting 97% aggregate accuracy.

# Sources
- Course material and practice exams listed in the README (study notes reworded and reorganized by the official guide).
- Claude Certified Architect – Foundations Exam Guide, v1.0 (July 2026), exam code CCAR-F.
- Claude Code docs, Memory (CLAUDE.md): https://code.claude.com/docs/en/memory.md
- Claude Code docs, Skills: https://code.claude.com/docs/en/skills.md
- Claude Code docs, Subagents: https://code.claude.com/docs/en/sub-agents.md
- Claude Code docs, Permission modes: https://code.claude.com/docs/en/permission-modes.md
- Claude Code docs, Headless mode: https://code.claude.com/docs/en/headless.md
- Claude Code docs, CLI reference: https://code.claude.com/docs/en/cli-reference.md
- Claude Code docs, MCP: https://code.claude.com/docs/en/mcp.md
- Claude Code docs, Tools reference: https://code.claude.com/docs/en/tools-reference.md
- Claude Code docs, Best practices: https://code.claude.com/docs/en/best-practices.md
- Agent SDK docs, Agent loop: https://code.claude.com/docs/en/agent-sdk/agent-loop.md
- Agent SDK docs, Subagents: https://code.claude.com/docs/en/agent-sdk/subagents.md
- Agent SDK docs, Hooks: https://code.claude.com/docs/en/agent-sdk/hooks
- Agent SDK docs, Sessions: https://code.claude.com/docs/en/agent-sdk/sessions.md
- Claude API docs, Implement tool use: https://platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tool-use
- Claude API docs, Handle tool calls: https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls
- Claude API docs, Handling stop reasons: https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons
- Claude API docs, Structured outputs: https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- Claude API docs, Batch processing: https://platform.claude.com/docs/en/build-with-claude/batch-processing
- Claude API docs, Prompting best practices (multishot): https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/multishot-prompting
- MCP specification, Tools: https://modelcontextprotocol.io/specification/2025-11-25/server/tools
- Anthropic Engineering, Building effective agents: https://www.anthropic.com/engineering/building-effective-agents
- Anthropic Engineering, How we built our multi-agent research system: https://www.anthropic.com/engineering/multi-agent-research-system
- Anthropic Engineering, Writing effective tools for agents: https://www.anthropic.com/engineering/writing-tools-for-agents
- Anthropic Engineering, Effective context engineering for AI agents: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents

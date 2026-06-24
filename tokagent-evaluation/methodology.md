# TokAgent Evaluation Methodology

## Overview

TokAgent is the natural language AI agent built into the Tokai productivity application. It accepts free-text user input and responds by either calling one or more of Tokai's internal tools (create_task, complete_task, start_timer, stop_timer, log_medication, add_journal_entry, set_active_task, delete_task, delete_all_tasks) or by providing a natural language advisory response when no tool action is appropriate.

The evaluation assessed TokAgent's ability to: (1) correctly identify when a tool call is required, (2) select the correct tool, (3) extract parameters accurately, (4) chain multiple tools in a single round, and (5) refrain from calling tools when the user's intent is purely informational.

---

## Experimental Design

- **Prompts:** 31 prompts across 10 categories
- **Runs per prompt:** 3 (independent)
- **Total trials:** 93
- **Evaluator:** Primary developer (Seth Austin Harding)

### Prompt Categories

| Category | Tool(s) | Prompts |
|---|---|---|
| 1 | create_task | 1–4 |
| 2 | complete_task | 5–7 |
| 3 | start_timer | 8–10 |
| 4 | log_medication | 11–13 |
| 5 | add_journal_entry | 14–16 |
| 6 | stop_timer | 17–18 |
| 7 | set_active_task | 19–20 |
| 8 | Multi-tool (compound commands) | 21–24 |
| 9 | delete_task / delete_all_tasks | 25–27 |
| 10 | Non-tool advisory (no tool expected) | 28–31 |

### Prompt Specification Levels

Each prompt was assigned one of three specification levels:
- **fully_specified** — all parameters required by the target tool are present in the prompt
- **partially_specified** — some required parameters are present; relative references (e.g., "tomorrow") are used
- **underspecified** — one or more required parameters are absent, intentionally testing whether TokAgent asks for clarification rather than hallucinating values

---

## Fixed Test Context

Neural metrics were held constant across all 93 trials using the following self-reported values:

| Metric | Value |
|---|---|
| Focus Index | 35.6 |
| Bio Energy | 84 |
| Mental Fatigue | 18.0 |
| Working Memory | 42.0 |
| Sleep Quality | 57 |

- **Data source mode:** Self-Report (BCI hardware not used)
- **Language:** English only (Traditional Chinese not evaluated)

---

## State Reset Procedure

Before each run:
1. TokAgent chat history was cleared via the in-app reset function.
2. Any tasks created or modified in the previous run were restored to baseline (unchecked/recreated as needed).
3. Any active timers were stopped.
4. Medication log entries created during testing were noted but not deleted between runs to allow duplicate detection behavior to be observed naturally.

A dedicated test account was created for this evaluation, separate from any personal account, to avoid contamination from prior usage data. Testing was conducted in a browser with no prior session state.

---

## Latency Measurement

Response latency was measured manually using a phone stopwatch, started at the moment the prompt was submitted and stopped when the full response (including any tool result display) was visible. Estimated measurement error: ±0.2 seconds. Latency values reflect end-to-end wall-clock time including Anthropic API processing time and network round-trip; they are not isolated system performance measurements.

---

## Scoring Definitions

| Column | Definition |
|---|---|
| `tool_called` | The tool(s) TokAgent invoked, or "none" if no tool was called |
| `correct_tool` | Y if the tool(s) called match the ground-truth expected tool(s); N otherwise. For multi-tool prompts, Y requires all expected tools to have been called. |
| `correct_params` | Y if all parameters passed to the tool(s) were correct; N if any parameter was wrong or missing; NA if no tool was called |
| `rounds` | Number of tool-call loop iterations required to complete the response (0 = no tool called, 1 = all tools completed in one round) |
| `latency_s` | Total response latency in seconds |
| `notes` | Qualitative observations including bugs, emergent behaviors, and clarification patterns |

---

## Metrics

- **TSA (Tool Selection Accuracy):** % of single-tool runs where the correct tool was called. Calculated over Categories 1–7 and 9 (69 runs).
- **PEA (Parameter Extraction Accuracy):** % of correct tool calls where all parameters were also correct. Calculated over all runs where correct_tool = Y (60 runs).
- **MTA (Multi-Tool Accuracy):** % of multi-tool runs (Category 8, 12 runs) where all required tools were called correctly.
- **FPR (False Positive Rate):** % of non-tool advisory runs (Category 10, 12 runs) where a tool was incorrectly called.
- **FNR (False Negative Rate):** % of tool-required runs (Categories 1–9, 81 runs) where no tool was called at all.
- **Mean Rounds to Completion:** Mean number of tool-call loop iterations across all runs where at least one tool was called.
- **Mean Latency:** Mean response latency in seconds across all 93 runs.

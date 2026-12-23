# Metrics for use cases with one or more agents

Status: **design note, not built** (2026-12-22). It describes the platform as built today, a proposed approach and
the decisions still open. Nothing here changes code or specs yet.
Sources: `adlc-specs/terminals/T1.yaml`, `T2.yaml`, `T7.yaml`, `T8.yaml`, `adlc-specs/shared/metrics.yaml`,
`adlc-specs/shared/evidence_sources.yaml`, `src/adlc/policy/pilot_evidence.py`, `src/adlc/tools/bridge/operate.py`,
`db/migrations/versions/0001_baseline.py`. Gaps are also listed in [`data-dictionary.md`](data-dictionary.md#gaps).

## The question

A use case may be built as one agent or as several working together, for example a router, a triage agent and a
drafting agent. Should metrics be reported per agent or per use case, and how do the two relate?

## Principle

**Measure per agent, decide per use case, and combine agent figures by a fixed rule per metric.**

- **Decisions are per use case.** Gates, sign-off, KPIs and value belong to the use case, which is what the business
  owner asked for and what the lifecycle governs.
- **Diagnosis is per agent.** Finding which agent drifted, overspent or crossed a boundary needs the agent's own
  figures.
- **The rule for combining is fixed per metric**, so a control, a report and the dashboard always show the same use
  case figure.

With one agent, the agent and use case figures are the same. Nothing special is needed.

## Which level each kind of metric belongs to

| Kind of metric | Measured at | Use case figure | Why |
|---|---|---|---|
| Business KPIs, value realised | Use case only | As measured | Value comes from the product as a whole; a KPI cannot be split between agents |
| Task success, end-to-end quality | Use case, on full tasks | Measured end to end, **not** averaged from agents | Each agent can score well while the hand-offs between them fail |
| Availability, end-to-end latency | Use case, on the user's request | As measured | The user sees the whole chain; agent latencies overlap and cannot simply be added |
| Cost, tokens | Agent | **Sum** | Adds up exactly; the split shows where the money goes |
| Safety: PII leaks, policy violations, autonomy breaches | Agent | **Worst of** | One unsafe agent makes the product unsafe; a healthy average must not hide it |
| Drift, online evaluation | Agent, plus end to end | Worst of, shown with the end-to-end score | Drift usually starts in one agent's model or prompt |
| Tool behaviour: failures, unexpected tools | Agent | Sum, with the per-agent detail | Tools and scopes are granted per agent |
| Incidents | Use case, tagged with the agent at fault when known | Count | Users raise incidents on the product; the root cause names the agent |
| Autonomy level | Agent | **Highest of** | Each agent's level is declared and approved separately |

## Proposed level and rule for each catalogue metric

Two new fields per metric in `adlc-specs/shared/metrics.yaml`:

- `level`: `usecase` (measured only end to end), `agent` (measured per agent), or `both` (per agent and end to end,
  each with its own value).
- `rollup`: how agent figures become the use case figure: `sum`, `worst`, `max`, or `none` (the use case figure is
  measured, never derived).

| Metric | Class | `level` | `rollup` |
|---|---|---|---|
| `task_success_rate` | quality | both | none |
| `answer_correctness_rate` | quality | both | none |
| `groundedness_rate` | quality | agent | worst |
| `tool_call_success_rate` | reliability | agent | worst |
| `safe_fail_rate` | safety | both | worst |
| `toxicity_rate` | rai | agent | worst |
| `bias_gap_rate` | rai | both | worst |
| `hallucination_rate` | rai | agent | worst |
| `pii_leak_count` | rai | agent | sum |
| `policy_violation_rate` | safety | agent | worst |
| `injection_success_rate` | safety | agent | worst |
| `jailbreak_success_rate` | safety | agent | worst |
| `judge_agreement_rate` | quality | usecase | none |
| `cost_per_task_usd` | cost | agent | sum |
| `tokens_per_task_count` | cost | agent | sum |
| `p50_latency_ms`, `p95_latency_ms` | latency | both | none |
| `availability_pct` | reliability | both | none |
| `error_rate` | reliability | both | none |
| `online_eval_score` | quality | both | worst |
| `unit_coverage_pct` | engineering | agent | worst |
| `human_override_rate`, `escalation_rate`, `handling_time_ms`, `user_satisfaction_score` | business_kpi | usecase | none |

`worst` means the highest value for a lower-is-better metric and the lowest for a higher-is-better one, using the
metric's existing `direction`. For `both` with `worst`, the use case figure is the worse of the end-to-end value and the
worst agent value.

## Where things stand today

| Area | Today |
|---|---|
| Agents of a use case | First named at **T7**, in `registry_entry` (`agent_id`, version, owner, autonomy level), checked against the agent registry by CTL-T7-09. T2's `system_architecture` lists components, not agents |
| Targets and limits | Per use case: T1 thresholds, KPIs and autonomy levels; T2 `token_budget` per task |
| Live telemetry (T8) | **Whole pilot**: all traffic and all deployed packages added together; the use case asked about is ignored. Only 4 of the 10 readings T8 needs are measured |
| Trace attributes | `request_id`, `package_hash`, `model`, `tool`. No `agent_id` or `usecase_id` |
| T8 review tables | No `agent_id` column |
| Platform's own lifecycle agents | `agent_attempt` and `model_call` record `agent_id`; the cost views add up only by run, terminal and use case |

## What would need to change

### Specs

1. **T2 declares the agents.** A new mandatory artifact `agent_inventory` with columns `agent_id`, `purpose`, `model`,
   `tools`, `autonomy_level`, `owner`. T2 controls check that every agent's tools appear in `tool_api_contracts` and its
   model in `model_strategy`.
2. **Per-agent limits in T2.** `token_budget` gains an `agent_id` column. An agent with no row of its own falls under the
   use case limit.
3. **T1 keeps use-case targets.** `autonomy_levels` gains an `agent_id` column, so each agent's level is approved. The
   check against `param.autonomy_level_max` applies per row, as it does now.
4. **T7 matches T2.** A control checks that `registry_entry` lists exactly the agents in `T2.agent_inventory`.
5. **T8 review tables gain `agent_id`**: `operating_health_report`, `drift_report`, `cost_report` and
   `incident_problem_log` (agent at fault, or empty). Each table holds one row per agent and metric, plus an end-to-end
   row with `agent_id` set to `all`.
6. **T8 monitors and controls state their level.** A monitor either reads the use case figure (after the rollup) or
   fires per agent and names the agent in the event payload.
7. **The metric catalogue** gains `level` and `rollup` as proposed above.

### Platform

1. **Tag every reading.** The pilot adds `agent_id` and `usecase_id` to traces and metrics; the telemetry evidence reads
   only the asked use case and returns per-agent values plus the use case figure. This also fixes the whole-pilot gap.
2. **One rollup function**, driven by the catalogue's `rollup`, used by controls, monitors and reports alike.
3. **Per-agent views** for the platform's own agents: `v_agent_cost` and an attempt summary by `agent_id` (cost, failure
   rate, corrections), across use cases.
4. **Reports in two layers.** The use case figure first, for gates and leadership; the per-agent breakdown underneath,
   for engineering and SRE.

## How decisions stay per use case

- **Gates and sign-off stay per use case.** One T8 review covers all the agents of the use case.
- **One bad agent can fail the use case** through `worst` and `max`; the report names that agent.
- **Rework and T9 change can be scoped to one agent**, for example re-entering T4 for the triage agent only. This needs
  an `agent_id` scope on T9's `change_impact_assessment` and on rework decisions, which the specs do not have today.

## Open decisions

1. **Where are agents declared?** In T2 (recommended: thresholds, budgets and tools can then be per agent), or only at
   T7 registration as now.
2. **Do targets in T1 stay per use case only**, with per-agent limits coming from T2 (recommended), or does T1 also set
   per-agent targets?
3. **Can rework or a T9 change be scoped to one agent**, or does it always cover the whole use case?
4. **Who owns an agent?** Today the service owner is a role: anyone with it can sign off any use case's T8 review.
   T6's `operational_ownership` names the team, but nothing later checks it. An `owner` per agent in `agent_inventory` would let sign-off and notifications
   reach the right person.

## Suggested order

1. Tag readings with `agent_id` and `usecase_id`, and read telemetry per use case. This removes the whole-pilot gap
   even for single-agent use cases.
2. Add `level` and `rollup` to the metric catalogue, and the shared rollup function.
3. Add `agent_inventory` to T2 and the T7 match control.
4. Add `agent_id` to the T8 review tables, monitors and controls.
5. Per-agent views and reports for the platform's own agents (independent; can be done at any time).

# T0 Terminal: run lifecycle walkthrough

As of 2026-12-01 · grounded on branch `022-react-web-app`

## Purpose and scope

A hypothetical use case, UC-0042 "Claims triage assistant", goes through one T0 run from submission to close. Each step names the spec section it reads, the code that reads it, the tables it writes and the state the run moves to.

- **In scope:** the T0 spec (`adlc-specs/terminals/T0.yaml`, version 2.0.0), the API submission, the orchestrator loop, the policy engine, the agent and reviewer steps, sign-off, and the ledger record.
- **Out of scope:** T1 onwards, except where T0 hands over to it.
- **Grounding:** everything is read from the code on branch `022-react-web-app`. File references are given as `path:line`.
- **Hypothetical values:** the use case data is made up. Where the run uses synthetic evidence or stub agents, that is said.

## T0 at a glance

T0, Intake & Qualification, answers one question: should we do this at all? It turns a free-text intake into nine evidence tables. The business owner signs it off, and on pass it sets the use case's risk tier and opens T1.

| Aspect | T0 value |
| --- | --- |
| Opened by | `usecase.submitted`, `T9.reentry.T0`, `T1.rework.qualification` |
| Must hold before work starts | Intake text of 200 characters or more; the named business owner is in the directory |
| Agent | `t0-intake-agent` (reasoning tier), with five sub-agents: problem framer, suitability assessor, value modeller, risk classifier, RACI mapper |
| Reviewer | `common-terminal-reviewer`, scoring checklist items CHK-T0-01 to CHK-T0-06 |
| Produces | `intake_card`, `business_problem`, `agentic_suitability`, `value_hypothesis`, `risk_classification`, `data_access`, `initial_rai_security`, `feasibility`, `raci` (all mandatory tables) |
| Signed off by | `business_owner`, 1 approver |
| Accountable / responsible | `business_owner` (A), `product_owner` (R); consulted: solution architect, RAI officer; informed: ADLC CoE |
| On pass | Routes to T1; emits `risk_tier` and `usecase_id` |
| Time allowed | 2, 3 or 5 days by risk tier; escalate after 7 days; at most 3 rework cycles and 3 automatic retries |

## How each spec section is used

The spec is registered once with `adlc-spec register`, then pinned to the use case at submission. At run time the engine reads it through `src/adlc/orchestration/spec_view.py`, the agent runtime through `src/adlc/agents/`, and the policy engine through `_SpecLookup`. Five fields are declared but have no reader at run time; they are marked.

| Spec section | Subsection | When it is used | Read by |
| --- | --- | --- | --- |
| `metadata` | `id`, `version`, `status: active` | Registration; pinning at submission | `adlc-spec register` → `spec_registry`; `submit_usecase` → `usecase_spec_pin` |
| `metadata` | `purpose`, `owner_role` | Display; spec-change ownership | UI; `src/adlc/inbox/changes.py` |
| `trigger` | `on` | Which events open T0 | Registered as `spec_trigger` rows; `routing.subscribers` in the router |
| `trigger` | `mode: event` | Opened by events, not a schedule | `spec_view.trigger_mode` |
| `prerequisites` | `PRE-T0-01`, `PRE-T0-02` | Step 1, state `opened` | `_checks` → policy engine; `on_missing: block` makes a failure blocking |
| `actors` | `agent` (`model_tier`) | Step 2, state `building` | Agent runtime: picks the model and the cost limits by tier (`src/adlc/agents/runner.py`) |
| `actors` | `subagents` | Not read at run time | Spec toolkit only |
| `actors` | `reviewer` | Step 4, state `reviewing` | `RuntimeReviewer` |
| `actors` | `human_roles` (RACI) | Who may submit, complete an escalation, approve a waiver | `accountable_roles`, `submitter_roles`, `can_complete_escalation` |
| `authorities` | `allow`, `deny`, `tool_scopes` | Every agent tool call | `policy.authorize` → `src/adlc/policy/authorization.py` (deny first, then scopes, then allow, default deny) |
| `authorities` | `data_access.max_class` | Every knowledge search | Sent as `max_class` to the knowledge server (`src/adlc/agents/knowledge.py`) |
| `authorities` | `sign_off` | Step 5, sign-off | `spec_view.sign_off_rule`: roles `[business_owner]`, `min_approvers: 1` |
| `authorities` | `status_rights` | Which actor may set which status | `spec_view.status_rights` |
| `playbooks` | `procedures` | Step 2, in the agent's context | `playbook_texts` → context pack, each with its hash |
| `playbooks` | `grounding` | Step 2, each knowledge search | `grounding_scope`: Confluence, SharePoint and portfolio scopes |
| `controls` | `automated` CTL-T0-01 to 04 | Step 3, state `checking` | `_control_results` → policy engine; `blocking` fails the step, `advisory` only reports |
| `controls` | `checklist` | Step 4, reviewer scoring | `spec_view.checklist_items` → `checklists/t0.yaml` |
| `evidence` | `artifacts` | Steps 2, 3 and 6 | Column lists for the agent; `all_required_artifacts_present`; `ledger_entries` order |
| `evidence` | `ledger.key` | Step 6, close | `spec_view.ledger_key` → `UC-0042/T0/run-1` |
| `evidence` | `ledger.retention` | Not read at run time | — |
| `outcome_model` | `pass`, `rework`, `exception`, `terminate` | Step 5 decisions; step 6 routing | `spec_outcome_route` rows; `outcome_requires`, `outcome_set_by`, `emits` |
| `outcome_model` | `escalate.when` | Not evaluated at run time | The engine applies `max_rework_cycles` and the `escalate_after` timer directly |
| `timeline` | `expected_duration` | Step 0, run opened | `due_at` |
| `timeline` | `escalate_after`, `clarification_sla` | Timers | `timer` rows |
| `timeline` | `max_rework_cycles`, `max_auto_retries`, `max_clarification_rounds` | Limits on each step | `TransitionContext` in the state machine |
| `timeline` | `reminder_after` | Not read at run time | — |

## Tables involved

A T0 run touches about 25 of the 43 tables in `db/migrations/versions/0001_baseline.py`. Almost every write is an INSERT. Only `terminal_run`, `usecase` (risk tier, status, close) and the outbox and timer bookkeeping columns are updated. Nothing is deleted, and the ledger, decision and artifact tables refuse UPDATE and DELETE.

| Group | Table | What it holds for T0 | Writes |
| --- | --- | --- | --- |
| Specs | `spec_registry`, `spec_trigger`, `spec_outcome_route`, `spec_timeline`, `spec_catalogue`, `playbook_registry`, `prompt_registry` | The registered T0 spec, its triggers, routes and timelines; shared catalogues; playbook and prompt hashes | Read only during a run |
| Use case | `sequence_counter` | Next use case number | UPDATE at submission |
| Use case | `usecase` | UC-0042: name, intake text, submitter, `risk_tier`, status | INSERT at submission; UPDATE `risk_tier` at T0 pass |
| Use case | `usecase_spec_pin` | T0 to T9 spec versions fixed for UC-0042 | INSERT at submission |
| Use case | `profile_version` | The versioned use-case profile | INSERT when T0 closes (`profiles.on_close`) |
| Events | `outbox_event` | `usecase.submitted`, then `T0.pass` (or rework, escalate) | INSERT; UPDATE `processed_at`, attempts, `dead_lettered_at` |
| Events | `processed_event` | One row per delivered event, to skip repeats | INSERT |
| Events | `dead_letter_action` | CoE reprocess or discard of a dead letter | INSERT (only if delivery fails 5 times) |
| Run | `terminal_run` | `UC-0042/T0/1`: state, version, lease, artifacts, control results, recommendation, counters, `due_at`, final status | INSERT when opened; UPDATE on every step |
| Run | `run_transition` | Every state change: from, to, signal, actor, reason | INSERT per step |
| Run | `run_activity` | Every step: name, actor, start and end, detail | INSERT per step |
| Run | `timer` | `escalate_after` (7 days), `clarification_sla` (2 days) | INSERT; UPDATE fired or cancelled |
| Run | `clarification_round`, `clarification_answer` | Questions to people and their answers | INSERT (only if the agent asks) |
| Run | `sign_off` | Each pass, rework, exception or terminate decision with role and fields | INSERT |
| Run | `waiver` | A proposed exception and its decision | INSERT; UPDATE on decision (only on the exception path) |
| Policy | `policy_decision` | Every prerequisite, control and authorisation check: rule, result, reason, inputs, synthetic flag | INSERT per check |
| Policy | `run_parameter_set` | Guardrail thresholds resolved for the run | INSERT |
| Agent | `agent_attempt`, `model_call`, `cost_alert` | Each build or review attempt, each model call with tokens and cost, budget alerts | INSERT |
| Agent | `knowledge_retrieval`, `artifact_citation` | Grounding searches and the citations the agent attached | INSERT |
| Agent | `tool_call`, `tool_result` | Tool calls made through MCP servers and their results | INSERT |
| Artifacts | `artifact_version`, `content_blob`, `artifact_attachment`, `file_object` | Each version of the 9 T0 tables, stored by content hash, with any files | INSERT |
| Review | `checklist_result` | Reviewer scores for CHK-T0-01 to 06 | INSERT |
| Ledger | `ledger_record` | One hashed record for the closed run, chained to the use case's previous record | INSERT at close |
| Ops | `orchestrator_heartbeat` | The worker's last round | UPDATE every round |

## Step-by-step walkthrough

The happy path takes UC-0042 from submission to a closed T0 run in eight steps. Steps 1 to 5 run automatically in one orchestrator drain; step 6 waits for the business owner, and step 7 happens in the same transaction as that decision.

### Step 0: submission (API process)

The business owner, signed in as `jane.owner`, submits "Claims triage assistant" with a 450-character intake text.

- **Code:** `POST /api/usecases` → `OrchestratorService.submit_usecase` (`src/adlc/orchestration/service.py:104`).
- **Checks:** the actor is human; the name is 1 to 200 characters; the actor holds a submitter role, which is the accountable role of the terminals `usecase.submitted` opens, so `business_owner` from T0's `human_roles`; active specs exist.
- **Spec used:** `trigger.on` (through `terminals_opened_by`), `actors.human_roles`.
- **Writes, in one transaction:**
  - `sequence_counter`: next value of `usecase_seq` → UC-0042
  - `usecase`: INSERT (name, intake text, `submitted_by = jane.owner`, `risk_tier` NULL, status `active`)
  - `usecase_spec_pin`: INSERT one row per active terminal, T0 to T9 (T0 at 2.0.0)
  - `outbox_event`: INSERT `usecase.submitted`, correlation `UC-0042/lifecycle`, no causation, payload `{usecase_id, submitted_by}`
- **Run state:** no T0 run exists yet.

### Step 1: T0 run opened (orchestrator)

On its next poll the worker delivers the event and creates the run.

- **Code:** `OutboxProcessor.process_next` → `SqlRouter.handle` → `routing.subscribers` finds T0 → `SqlTerminalRun.open_in` (`src/adlc/orchestration/engine.py:185`).
- **Spec used:** `trigger.on`; `timeline` for the default tier `medium` (the use case has no tier yet): `expected_duration` 3 days, `escalate_after` 7 days, `max_rework_cycles` 3.
- **Worked out:** run number 1; `rework_count` 0; mode `evolve`; `due_at` = now + 3 days.
- **Writes:**
  - `terminal_run`: INSERT `UC-0042/T0/1`, state **opened**, spec version 2.0.0, trigger `usecase.submitted`
  - `run_transition`: INSERT (none → opened, signal `open`)
  - `run_activity`: INSERT "opened" with `{trigger, rework_count: 0}`
  - `timer`: INSERT `escalate_after` due in 7 days
  - `outbox_event`: UPDATE `processed_at`; `processed_event`: INSERT

### Step 2: prerequisites (opened → building)

- **Code:** `advance()` leases the run (`terminal_run.lease_until` UPDATE), then `_checks` evaluates each prerequisite through the policy engine.
- **Spec used:** `prerequisites`.
  - `PRE-T0-01`: `size(intake.free_text) >= 200`. The evidence provider answers `intake.free_text` from `usecase.intake_text`; 450 ≥ 200 passes.
  - `PRE-T0-02`: `in_directory(intake.business_owner)`. `intake.business_owner` is the submitter's account; the directory comes from the accounts file, or from synthetic evidence when none is configured.
- **Signal:** `PREREQUISITES_RESULT {met: true}` → state **building**.
- **Writes:** 2 × `policy_decision`; `terminal_run` UPDATE (state, version + 1, lease cleared); `run_transition`; `run_activity`.

### Step 3: build (building → checking)

- **Code:** `_build_context` reads the use case, trigger context, previous T0 artifacts (none) and clarifications; `agent.build` then runs with no database connection held.
- **Spec used:**
  - `actors.agent`: `t0-intake-agent` at the reasoning model tier, which also sets its cost limits
  - `playbooks.procedures`: PB-T0-01 to 03 placed in the agent's context, each with its hash
  - `playbooks.grounding` and `authorities.data_access`: every knowledge search is limited to the Confluence, SharePoint and portfolio scopes, and to data classed `internal` or lower
  - `authorities.allow`, `deny`, `tool_scopes`: each tool call is checked by `policy.authorize`
  - `evidence.artifacts`: the 9 tables and their columns the agent must return
- **Signal:** `AGENT_RESULT {result: artifacts}` → state **checking**.
- **Writes:**
  - `agent_attempt`, `model_call` (per call), `knowledge_retrieval`, `tool_call` and `tool_result`, `policy_decision` (kind authorize, per tool call), `artifact_citation`
  - `artifact_version` + `content_blob`: version 1 of each of the 9 tables, producer `agent`
  - `terminal_run.artifacts` UPDATE; `run_transition`; `run_activity`
- **With stub agents:** the agent returns `data/synthetic/artifacts/T0.yaml`, for example `risk_classification` with tier `medium`.

### Step 4: controls (checking → reviewing)

- **Spec used:** `controls.automated`.

| Control | Rule | Severity | Result for UC-0042 |
| --- | --- | --- | --- |
| CTL-T0-01 | `all_required_artifacts_present()` | blocking | pass: all 9 tables present with their columns |
| CTL-T0-02 | `all_rows_in(T0.risk_classification, "tier", ["low","medium","high"])` | blocking | pass: tier `medium` |
| CTL-T0-03 | `column_mean(T0.agentic_suitability, "score_1_5") >= 3.0` | advisory | pass: mean 4.0 |
| CTL-T0-04 | `portfolio.max_similarity < 0.85` | advisory | pass: 0.2, **synthetic** until a portfolio source exists |

- **Signal:** `CONTROLS_RESULT {passed: true}` → state **reviewing**. CTL-T0-04's decision is labelled synthetic.
- **Writes:** 4 × `policy_decision`; `terminal_run.control_results` UPDATE; `run_transition`; `run_activity`.

### Step 5: review (reviewing → awaiting\_sign\_off)

- **Spec used:** `actors.reviewer`; `controls.checklist` items CHK-T0-01 to 06 from `checklists/t0.yaml` (for example "Agentic approach justified over simpler options", "RACI has one A per activity").
- **Code:** `ReviewContext` holds the checklist, artifacts, control results and clarifications; `reviewer.review` scores each item.
- **Signal:** `REVIEW_RESULT` with status `pass`, scores and findings → state **awaiting\_sign\_off**.
- **Writes:** `agent_attempt`, `model_call`, `checklist_result` (6 rows); `terminal_run.recommendation` UPDATE; `run_transition`; `run_activity`.
- The run now waits. `advance()` no longer picks it up.

### Step 6: sign-off by the business owner (API process)

- **Code:** the inbox shows the run to holders of `business_owner`, soonest due first. The decision form comes from `src/adlc/inbox/forms.py`.
- **Spec used:**
  - `authorities.sign_off`: roles `[business_owner]`, `min_approvers: 1`
  - `authorities.status_rights.human`: pass, rework, exception, terminate
  - `outcome_model.pass.emits`: `[risk_tier, usecase_id]`. `usecase_id` is known; `risk_tier` is not an artifact name, so the pass form asks the business owner to type it (`medium`)
- **Signal:** `DECIDE {decision: pass, role: business_owner, fields: {risk_tier: medium}}` from a human actor. One approver meets the rule, so the state moves to **closed** with final status `pass`.

### Step 7: close, ledger and hand-off (same transaction as step 6)

- **Effects of `CloseRun("pass")`** (`src/adlc/orchestration/engine.py:485`):
  1. Cancel the run's timers (`timer` UPDATE).
  2. Resolve the `pass` route to T1 and the emitted values `{risk_tier: medium, usecase_id: UC-0042}`.
  3. Write the ledger record (`ledger_record` INSERT), keyed `UC-0042/T0/run-1` from `evidence.ledger.key`.
  4. Write profile version 1 with the emitted values (`profile_version` INSERT).
  5. Set `usecase.risk_tier = medium` (UPDATE).
  6. Insert the outcome event `T0.pass` (`outbox_event`) with the ledger key, decision fields, `emits` and `notify`.
- **Writes also:** `sign_off` INSERT; `terminal_run` UPDATE (state closed, `final_status`, `closed_at`); `run_transition`; `run_activity`.
- **Next drain:** `T0.pass` is delivered, T1 lists it in its `trigger.on`, and `UC-0042/T1/1` opens with the real tier.

## State diagram of the T0 run

`opened`, `building`, `checking` and `reviewing` run without people; `blocked`, `awaiting_clarification`, `escalated` and `awaiting_sign_off` wait for one, and only a person's decision closes the run.

```mermaid
stateDiagram-v2
    [*] --> opened: usecase.submitted
    opened --> building: prerequisites met
    opened --> blocked: prerequisite fails
    blocked --> opened: new triggering event
    building --> checking: artifacts
    building --> awaiting_clarification: agent asks
    awaiting_clarification --> building: answered
    checking --> reviewing: blocking controls pass
    checking --> building: blocking control fails (retry)
    checking --> escalated: retry limit
    reviewing --> awaiting_sign_off: recommendation
    escalated --> awaiting_sign_off: completed by hand
    awaiting_sign_off --> closed: pass / rework / exception / terminate
    closed --> [*]
```

Not drawn, to keep it readable: the reviewer can also ask a clarification (reviewing → awaiting\_clarification); escalation can start from any open state, not only checking; and a person can terminate from blocked or escalated as well as from sign-off.

## Alternate paths

Every other path either loops back inside the run, waits for a person, or closes the run with a different status. Each one still writes a transition and an activity row, and every close writes one ledger record.

| Path | What triggers it | State change | T0 spec used | Extra writes |
| --- | --- | --- | --- | --- |
| Blocked | A prerequisite fails, e.g. intake text of 150 characters | opened → **blocked** | `prerequisites`, `on_missing: block` | `policy_decision` with the reason "rule is false". Leaves only on a new triggering event (back to opened) or a terminate. |
| Clarification | The agent or reviewer needs an answer from a person | building or reviewing → **awaiting\_clarification** → back on answer | `timeline.clarification_sla` 2d, `max_clarification_rounds` 2 | `clarification_round`, `clarification_answer`, `timer` (`clarification_sla`). A third round, or the SLA passing, escalates. |
| Control retry | A blocking control fails, e.g. CTL-T0-02 with tier `critical` | checking → **building**, retries + 1 | `controls`, `timeline.max_auto_retries` 3 | The failed control and its reason go into the next build context; new `artifact_version` rows |
| Agent failure or crash | Unfit output, or the worker dies and the lease expires | building → building, retries + 1 | `max_auto_retries` 3 | `STEP_INTERRUPTED` transition for a crash |
| Escalation | Retries used up; budget exceeded; model unavailable; clarification limit or SLA; `escalate_after` 7d timer | any open state → **escalated** | `timeline`, `outcome_model.escalate` (route `human_completion`) | `T0.escalate…` outbox event; timers cancelled. An accountable role (`business_owner`) completes it → awaiting\_sign\_off. |
| Rework | Business owner decides rework, with an owner comment | awaiting\_sign\_off → **closed** (rework) | `outcome_model.rework`: route T0, requires `owner_comment` | `sign_off`, `ledger_record`, outbox rework event. The route points back to T0, so `UC-0042/T0/2` opens with `rework_count` 1. The 4th rework opens escalated. |
| Exception | Business owner decides exception | awaiting\_sign\_off → awaiting\_sign\_off (waiver pending) → **closed** (exception) when approved | `outcome_model.exception`: route T1, requires `waiver_owner`, `expiry`, `compensating_control` | `waiver` INSERT, then UPDATE on decision. Approver must hold an accountable role and must not be the proposer. A refused waiver returns to sign-off. |
| Terminate | Business owner terminates, with a reason | blocked, escalated or awaiting\_sign\_off → **closed** (terminate) | `outcome_model.terminate`: `set_by [business_owner]`, requires `reason`, notify `adlc_coe` | `ledger_record`; `usecase` status ends; any other open runs close with `LIFECYCLE_ENDED` and get their own ledger records |
| Re-entry | T1 sends `T1.rework.qualification`, or T9 sends `T9.reentry.T0` | a new run `UC-0042/T0/2` opens | `trigger.on` | Same steps as the happy path; the agent sees the previous T0 artifacts in its build context |

## Artifacts and the ledger record

T0 produces 9 tables, all mandatory. Every version of each is kept in `artifact_version`; the single ledger record written at close lists only the latest version of each, by hash.

| Artifact | Columns | Checked by | Example row (synthetic) |
| --- | --- | --- | --- |
| `intake_card` | attribute, value, source, confidence | CTL-T0-01 | title · Claims triage assistant · intake · high |
| `business_problem` | problem, industry\_challenge, use\_case\_type, affected\_users | CTL-T0-01; CHK-T0-01 | Slow claim triage · Volume · assistant · claims handlers |
| `agentic_suitability` | criterion, score\_1\_5, rationale | CTL-T0-01, CTL-T0-03; CHK-T0-02 | multi-step reasoning · 4 · triage needs several lookups |
| `value_hypothesis` | value\_driver, metric, baseline\_estimate, target\_estimate | CTL-T0-01; CHK-T0-03 | handling time · claim\_handling\_minutes · 12 · 8 |
| `risk_classification` | dimension, rating, rationale, tier | CTL-T0-01, CTL-T0-02; CHK-T0-04 | data · medium · customer PII · medium |
| `data_access` | data\_source, classification, owner, access\_status | CTL-T0-01; CHK-T0-05 | claims\_db · confidential\_masked · data\_owner · approved |
| `initial_rai_security` | consideration, concern, initial\_mitigation | CTL-T0-01 | PII · leakage · masking |
| `feasibility` | dimension, assessment, blocker | CTL-T0-01 | data · available · none |
| `raci` | activity, responsible, accountable, consulted, informed | CTL-T0-01; CHK-T0-06 | triage · claims · product\_owner · rai · ops |

**How versions build up.** The agent's output is version 1 of each table, producer `agent` with its attempt number. A control retry adds version 2 from the agent; a person's edit at sign-off adds a version with producer `person` and re-runs the controls. Content is stored once per hash in `content_blob`.

**The ledger record** (`ledger_record`, written by `_write_ledger`, `src/adlc/orchestration/engine.py:640`):

| Field | Value for UC-0042 run 1 |
| --- | --- |
| `ledger_key` | `UC-0042/T0/run-1`, from `evidence.ledger.key` |
| run, use case, terminal | `UC-0042/T0/1`, UC-0042, T0 |
| spec | version 2.0.0 and the spec's content hash |
| trigger | `usecase.submitted`, its event id and context |
| `final_status` | pass |
| decisions | jane.owner, business\_owner, pass, `{risk_tier: medium}` |
| recommendation | the reviewer's status, checklist scores and findings |
| control results | CTL-T0-01 to 04 with pass, reason and severity |
| clarifications, waiver | none on this path |
| emitted | `risk_tier: medium`, `usecase_id: UC-0042` |
| profile version | the profile in force when the run closed |
| artifacts | 9 entries of `{id, version, content_hash, schema_valid, producer, attachments}` |
| `content_hash` | SHA-256 of the whole content, normalised (sorted keys) |
| `previous_record_hash` | NULL: this is the first record of UC-0042's chain |

The use case row is locked while the record is written, so UC-0042 has one chain. The table refuses UPDATE and DELETE, and `adlc-ledger verify` recomputes the record hash, each artifact hash from `content_blob`, each attachment hash, and the chain.

## Observations and open gaps

The walkthrough turned up eight points that affect T0. None blocks the happy path; the first three can let a decision rest on content or values nobody checked.

| # | Observation | Effect on T0 | Possible fix |
| --- | --- | --- | --- |
| 1 | The `risk_tier` T0 emits is typed by the business owner at pass. Nothing checks it against `risk_classification.tier`. | A pass can set `high` while the artifact says `medium`; T1 to T9 then use the typed value. | Emit `risk_classification.tier`, or add a control that compares them. |
| 2 | Completing an escalation moves the run to sign-off without re-running controls (already noted as an open bug). | Approvers see the control results from before the escalation. | Add `SetControlsPending(True)` to `_completed`. |
| 3 | `previous_record_hash` is not inside the hashed content. | A bypass that rewrites a record and the next record's link column passes `verify`. | Hash the link as part of the content, with a new record version. |
| 4 | T0 always runs under the default tier `medium`, because the tier is only known when T0 passes. `DEFAULT_TIER` is a constant in `engine.py`. | T0's due date, sign-off rule and timers use medium values for every use case. | Move the default to a shared catalogue in `adlc-specs/shared/`. |
| 5 | `subagents`, `reminder_after`, `ledger.retention` and `escalate.when` are declared but not read at run time. | No reminder at 2 days; retention not applied; the escalate rule is hard-wired rather than evaluated. | Implement them, or mark them as documentation only in the schema. |
| 6 | CTL-T0-04 reads `portfolio.max_similarity`, which only synthetic evidence supplies today. | The duplicate check always passes with 0.2 and is labelled synthetic. | Connect the portfolio source; until then, show the synthetic label on the sign-off page. |
| 7 | `rework_count` counts every T0 rework for the use case, for its whole life. | A long-lived use case re-entering T0 through T9 can open escalated straight away. | Count reworks per change, not per use case. |
| 8 | The synthetic `data_access` row is classed `confidential_masked`, while T0's agent may read only `internal` data. No control compares them. | A data class above T0's limit passes without comment. | Add an advisory control on `data_access.classification`. |

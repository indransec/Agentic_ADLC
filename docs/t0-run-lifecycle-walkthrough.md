# T0 Terminal: run lifecycle walkthrough

As of 2026-12-01

## Purpose and scope

A hypothetical use case, UC-0042 "Claims triage assistant", goes through one T0 run from submission to close. Each step names the spec section it uses, the platform service that acts, the tables written and the state the run moves to.

- **In scope:** the T0 spec (`adlc-specs/terminals/T0.yaml`, version 2.0.0) and the services that carry a T0 run: API, orchestrator, policy engine, agent runtime, ledger.
- **Out of scope:** T1 onwards, except where T0 hands over to it, and code-level detail. Services are named by role; spec keys, tables and columns are named exactly.
- **Grounding:** behaviour is taken from the platform as built on 1 December 2026.
- **Hypothetical values:** the use case data is made up. Where the run uses synthetic evidence or stub agents, that is said.

## Services involved

Six platform services take part in a T0 run. People reach the platform only through the API; agents act only when the orchestrator calls them.

| Service | Role in a T0 run |
| --- | --- |
| Web app and API | Takes the submission, shows the inbox, records sign-off decisions and edits |
| Orchestrator | Delivers events from the outbox, opens the T0 run, steps it through its states, fires timers, closes it |
| Policy engine | Evaluates prerequisites and controls, and authorizes every agent tool call |
| Agent runtime | Runs the T0 builder agent and the common reviewer, through the model gateway and the knowledge service |
| Spec registry | Holds the registered T0 spec version and its shared catalogues; the run reads the version pinned at submission |
| Ledger | Stores artifact versions by content hash and writes the hash-chained ledger record at close |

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

The spec is registered once in the spec registry, then pinned to the use case at submission, so a later spec change never alters a running T0. Four fields are declared but not used at run time yet; they are marked.

| Spec section | Subsection | When it is used | Used by |
| --- | --- | --- | --- |
| `metadata` | `id`, `version`, `status: active` | Registration; pinning at submission | Spec registry (`spec_registry`); API at submission (`usecase_spec_pin`) |
| `metadata` | `purpose`, `owner_role` | Display; who owns spec changes | Web app; spec-change review |
| `trigger` | `on` | Which events open T0 | Orchestrator event routing (registered as `spec_trigger` rows) |
| `trigger` | `mode: event` | Opened by events, not a schedule | Orchestrator |
| `prerequisites` | `PRE-T0-01`, `PRE-T0-02` | Step 2, state `opened` | Policy engine; `on_missing: block` makes a failure blocking |
| `actors` | `agent` (`model_tier`) | Step 3, state `building` | Agent runtime: model tier and cost limits |
| `actors` | `subagents` | Not used at run time | Spec validation only |
| `actors` | `reviewer` | Step 5, state `reviewing` | Agent runtime (reviewer) |
| `actors` | `human_roles` (RACI) | Who may submit, complete an escalation, approve a waiver | API and inbox role checks |
| `authorities` | `allow`, `deny`, `tool_scopes` | Every agent tool call | Policy engine authorization: deny first, then tool scopes, then allow, default deny |
| `authorities` | `data_access.max_class` | Every knowledge search; model choice | Agent runtime, knowledge service and model gateway |
| `authorities` | `sign_off` | Step 6, sign-off | API decision rules: roles `[business_owner]`, `min_approvers: 1` |
| `authorities` | `status_rights` | Which actor may set which status | Orchestrator and API |
| `playbooks` | `procedures` | Step 3, in the agent's context | Agent runtime context pack, each playbook with its hash |
| `playbooks` | `grounding` | Step 3, each knowledge search | Knowledge service scope: Confluence, SharePoint, portfolio |
| `controls` | `automated` CTL-T0-01 to 04 | Step 4, state `checking` | Policy engine; `blocking` fails the step, `advisory` only reports |
| `controls` | `checklist` | Step 5, reviewer scoring | Reviewer, from `checklists/t0.yaml` |
| `evidence` | `artifacts` | Steps 3, 4 and 7 | Agent output format; CTL-T0-01; order of ledger entries |
| `evidence` | `ledger.key` | Step 7, close | Ledger: `UC-0042/T0/run-1` |
| `evidence` | `ledger.retention` | Not used at run time | — |
| `outcome_model` | `pass`, `rework`, `exception`, `terminate` | Step 6 decisions; step 7 routing | API decision rules (`requires`, `set_by`); orchestrator routing (`spec_outcome_route`, `emits`) |
| `outcome_model` | `escalate.when` | Not evaluated at run time | The orchestrator applies `max_rework_cycles` and the `escalate_after` timer directly |
| `timeline` | `expected_duration` | Step 1, run opened | Orchestrator sets `due_at` |
| `timeline` | `escalate_after`, `clarification_sla` | Timers | Orchestrator timer service (`timer` rows) |
| `timeline` | `max_rework_cycles`, `max_auto_retries`, `max_clarification_rounds` | Limits on each step | Orchestrator state machine |
| `timeline` | `reminder_after` | Not used at run time | — |

## Tables involved

A T0 run touches about 25 of the platform's 43 tables. Almost every write is an INSERT. Only `terminal_run`, `usecase` (risk tier, status, close) and the outbox and timer bookkeeping columns are updated. Nothing is deleted, and the ledger, decision and artifact tables refuse UPDATE and DELETE.

| Group | Table | What it holds for T0 | Writes |
| --- | --- | --- | --- |
| Specs | `spec_registry`, `spec_trigger`, `spec_outcome_route`, `spec_timeline`, `spec_catalogue`, `playbook_registry`, `prompt_registry` | The registered T0 spec, its triggers, routes and timelines; shared catalogues; playbook and prompt hashes | Read only during a run |
| Use case | `sequence_counter` | Next use case number | UPDATE at submission |
| Use case | `usecase` | UC-0042: name, intake text, submitter, `risk_tier`, status | INSERT at submission; UPDATE `risk_tier` at T0 pass |
| Use case | `usecase_spec_pin` | T0 to T9 spec versions fixed for UC-0042 | INSERT at submission |
| Use case | `profile_version` | The versioned use-case profile | INSERT when T0 closes with emitted values |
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

The happy path takes UC-0042 from submission to a closed T0 run in eight steps. Steps 1 to 5 run automatically, one after another, in the orchestrator. Step 6 waits for the business owner, and step 7 happens in the same transaction as that decision.

**TriageBot annotations.** Each step ends with a "TriageBot at step N" table. It follows the IT Service Desk Triage reference use case (`data/reference_usecases/it-service-desk.yaml`), the TriageBot that the demo and the TriageBot deck walk through. Each row pairs a part of that submission with the spec section that drives the step, and says what results. Values marked *expected* come from the reference file and the playbooks, not from a recorded run. The step bodies keep the UC-0042 example.

### Step 0: submission (API)

The business owner, signed in as `jane.owner`, submits "Claims triage assistant" with a 450-character intake text.

- **Service:** the API accepts the submission.
- **Checks:**
  - the person is signed in, and the name is 1 to 200 characters;
  - the person holds a submitter role: the accountable role of the terminals that `usecase.submitted` opens, here `business_owner` from T0's `human_roles`;
  - active specs exist.
- **Spec used:** `trigger.on`, `actors.human_roles`.
- **Writes, in one transaction:**
  - `sequence_counter`: next use case number, UC-0042
  - `usecase`: INSERT (name, intake text, `submitted_by = jane.owner`, `risk_tier` empty, status `active`)
  - `usecase_spec_pin`: INSERT one row per active terminal, T0 to T9 (T0 at 2.0.0)
  - `outbox_event`: INSERT `usecase.submitted`, correlation `UC-0042/lifecycle`, payload `{usecase_id, submitted_by}`
- **Run state:** no T0 run exists yet.

**TriageBot at step 0**

| From the TriageBot submission | Spec that drives it | Result |
| --- | --- | --- |
| Name "IT Service Desk Triage" | API rule, not the spec: name 1 to 200 characters | Accepted |
| Intake text, 611 characters: 14,000 tickets a month from 6,000 employees; 18 resolver groups; 22% reassigned at least once; propose category, priority and resolver group and draft the first reply; analysts keep the final decision; security tickets never closed automatically; success is under 10% reassignments and first assignment within 15 minutes | Stored as the use case's intake, which the spec reads as `intake.free_text` (shared catalogue `evidence_sources`) | Saved on `usecase`; read again at step 2 and step 3 |
| Submitted by the business owner | `actors.human_roles`: `business_owner` is RACI A for T0, so holds the submitter role for `usecase.submitted` | Submitter allowed; becomes `intake.business_owner` |
| The submission itself | `trigger.on: usecase.submitted` | Outbox event written; every terminal's active spec is pinned (T0 at 2.0.0) |

### Step 1: T0 run opened (orchestrator)

The orchestrator polls the outbox, delivers `usecase.submitted`, sees that T0's `trigger.on` lists it, and opens the run.

- **Spec used:** `trigger.on`; `timeline` at the default tier `medium`, since the use case has no tier yet: `expected_duration` 3 days, `escalate_after` 7 days, `max_rework_cycles` 3.
- **Worked out:** run number 1; `rework_count` 0; `due_at` = now + 3 days.
- **Writes:**
  - `terminal_run`: INSERT `UC-0042/T0/1`, state **opened**, spec version 2.0.0, trigger `usecase.submitted`
  - `run_transition`: INSERT (none → opened)
  - `run_activity`: INSERT "opened" with the trigger and rework count
  - `timer`: INSERT `escalate_after`, due in 7 days
  - `outbox_event`: UPDATE `processed_at`; `processed_event`: INSERT

**TriageBot at step 1**

| From the TriageBot submission | Spec that drives it | Result |
| --- | --- | --- |
| Event `usecase.submitted` | `trigger.on: [usecase.submitted, T9.reentry.T0, T1.rework.qualification]` | T0 run 1 opens, state **opened** |
| No risk tier yet: TriageBot's tier is set only when T0 passes | `timeline` read at the default tier `medium`: `expected_duration.medium: 3d`, `reminder_after: 2d`, `escalate_after: 7d` | Due in 3 days; escalation timer at 7 days |

### Step 2: prerequisites (opened → building)

- **Service:** the orchestrator takes a short lease on the run (`terminal_run.lease_until`) and asks the policy engine to evaluate each prerequisite.
- **Spec used:** `prerequisites`.
  - `PRE-T0-01`: `size(intake.free_text) >= 200`. The evidence for `intake.free_text` is the use case's intake text; 450 ≥ 200 passes.
  - `PRE-T0-02`: `in_directory(intake.business_owner)`. The business owner is the submitter's account. The directory is the platform's account list, or synthetic evidence when none is configured.
- **Result:** prerequisites met → state **building**.
- **Writes:** 2 × `policy_decision`; `terminal_run` UPDATE (state, version + 1, lease cleared); `run_transition`; `run_activity`.

**TriageBot at step 2**

| From the TriageBot submission | Spec that drives it | Result |
| --- | --- | --- |
| Intake text of 611 characters | `PRE-T0-01`: `size(intake.free_text) >= 200`, `on_missing: block` | Pass: 611 ≥ 200 |
| The business owner who submitted | `PRE-T0-02`: `in_directory(intake.business_owner)`, `on_missing: block` | Pass: the account exists |
| (If either failed) | `on_missing: block` | State **blocked**; today only terminate or the 7-day escalation ends it |

### Step 3: build (building → checking)

- **Service:** the orchestrator gathers the build context: the use case, trigger, any previous T0 artifacts (none here) and any clarification answers. The agent runtime then runs the T0 agent. The database is not held open while the agent works.
- **Spec used:**
  - `actors.agent`: `t0-intake-agent` at the reasoning model tier, which also sets its cost limits
  - `playbooks.procedures`: PB-T0-01 to 03 placed in the agent's context, each with its hash
  - `playbooks.grounding` and `authorities.data_access`: every knowledge search is limited to the Confluence, SharePoint and portfolio scopes, and to data classed `internal` or lower
  - `authorities.allow`, `deny`, `tool_scopes`: the policy engine authorizes each tool call
  - `evidence.artifacts`: the 9 tables and their columns the agent must return
- **Result:** artifacts returned → state **checking**.
- **Writes:**
  - `agent_attempt`, `model_call` (per call), `knowledge_retrieval`, `tool_call` and `tool_result`, `policy_decision` (one per tool call), `artifact_citation`
  - `artifact_version` + `content_blob`: version 1 of each of the 9 tables, producer `agent`
  - `terminal_run.artifacts` UPDATE; `run_transition`; `run_activity`
- **With stub agents:** the agent returns the synthetic T0 data set, for example `risk_classification` with tier `medium`.

**TriageBot at step 3**

The agent (`actors.agent`: `t0-intake-agent`, reasoning tier, prompt 1.1.0) turns the intake into the 9 tables of `evidence.artifacts`. It searches SharePoint, Confluence and the portfolio before drafting (`playbooks.grounding`, `tool_scopes`), and only data classed `internal` or lower is returned (`data_access.max_class`).

| From the TriageBot submission | Artifact it feeds | Spec that shapes it | Expected for TriageBot |
| --- | --- | --- | --- |
| Name, owner, the ask in one line | `intake_card` | PB-T0-01 T0 intake playbook | Title, sponsor and scope rows, each with `source` and `confidence` |
| 14,000 tickets a month, 18 resolver groups, 22% reassigned | `business_problem` | PB-T0-01 | Misrouted tickets delay resolution for 6,000 employees; users: first-line analysts |
| Propose category, priority and group; draft the first reply; analysts decide | `agentic_suitability` | PB-T0-02 agentic suitability rubric (agentic vs RPA vs rules vs classic ML) | Scores `score_1_5` per criterion; a classic classifier is the obvious alternative for routing, so the rationale must say why drafting and lookups need an agent |
| Under 10% reassignments; first assignment within 15 minutes | `value_hypothesis` | Column schema in `evidence.artifacts` | Reassignment rate: baseline 22%, target under 10%; time to first assignment: target 15 minutes |
| Internal employees; assistant proposes, analyst decides; security tickets never closed automatically; 14,000 a month | `risk_classification` | PB-T0-03 risk classification (one row per dimension, plus `overall` = highest) | Customer impact, autonomy and data rate `low`; scale rates `high` by the rubric alone (over 10,000 a month) unless the AI policy in the knowledge sources sets the tier. The reference expects `low`, set by the business owner at step 6 |
| Ticket data, not described in the intake | `data_access` | `data_access.max_class: internal`; PB-T0-01: ask when a fact a mandatory artifact needs is still missing after searching | Searched first; if the owner is not found, a clarification to the business owner (`clarification_sla: 2d`, at most 2 rounds). Reference answer: "Tickets are internal data owned by the IT operations director; personal data is masked." |
| Security tickets never closed automatically; personal data in tickets | `initial_rai_security` | PB-T0-01 | Concerns: auto-closing security tickets, personal data in free text; mitigations: human approval, masking |
| Routing data and a reply-drafting step | `feasibility` | PB-T0-01 | Data available from the ticket system; no blocker |
| Analysts, business owner, IT operations | `raci` | `actors.human_roles` (RACI from the spec) | One accountable role per activity |

If the agent asks a clarification, the run moves to **awaiting\_clarification** and resumes in the same run once answered: it is not a rework.

### Step 4: controls (checking → reviewing)

- **Service:** the policy engine evaluates each automated control against the artifacts.
- **Spec used:** `controls.automated`.

| Control | Rule | Severity | Result for UC-0042 |
| --- | --- | --- | --- |
| CTL-T0-01 | `all_required_artifacts_present()` | blocking | pass: all 9 tables present with their columns |
| CTL-T0-02 | `all_rows_in(T0.risk_classification, "tier", ["low","medium","high"])` | blocking | pass: tier `medium` |
| CTL-T0-03 | `column_mean(T0.agentic_suitability, "score_1_5") >= 3.0` | advisory | pass: mean 4.0 |
| CTL-T0-04 | `portfolio.max_similarity < 0.85` | advisory | pass: 0.2, **synthetic** until a portfolio source exists |

- **Result:** blocking controls pass → state **reviewing**. CTL-T0-04's decision is labelled synthetic.
- **Writes:** 4 × `policy_decision`; `terminal_run.control_results` UPDATE; `run_transition`; `run_activity`.

**TriageBot at step 4**

| Control (`controls.automated`) | What it checks in TriageBot's artifacts | Expected result |
| --- | --- | --- |
| CTL-T0-01 `all_required_artifacts_present()`, blocking | All 9 tables exist with the columns `evidence.artifacts` lists | Pass |
| CTL-T0-02 `all_rows_in(T0.risk_classification, "tier", ["low","medium","high"])`, blocking | Every dimension row, including `scale` and `overall`, carries a valid tier | Pass |
| CTL-T0-03 `column_mean(T0.agentic_suitability, "score_1_5") >= 3.0`, advisory | The mean suitability score for an assistant that proposes routing and drafts replies | Depends on the agent's scores; a miss is shown but does not block |
| CTL-T0-04 `portfolio.max_similarity < 0.85`, advisory | Whether a similar triage agent already exists in the portfolio | Labelled synthetic until a portfolio source is connected |

A failed blocking control sends the run back to **building** with the failure in the agent's context (`timeline.max_auto_retries: 3`); past that limit it escalates.

### Step 5: review (reviewing → awaiting\_sign\_off)

- **Service:** the agent runtime runs the common reviewer. It sees the checklist, the artifacts, the control results and any clarifications, and scores each item.
- **Spec used:** `actors.reviewer`; `controls.checklist` items CHK-T0-01 to 06 from `checklists/t0.yaml`, for example "Agentic approach justified over simpler options" and "RACI has one A per activity".
- **Result:** recommendation `pass` with scores and findings → state **awaiting\_sign\_off**.
- **Writes:** `agent_attempt`, `model_call`, `checklist_result` (6 rows); `terminal_run.recommendation` UPDATE; `run_transition`; `run_activity`.
- The run now waits for a person. The orchestrator no longer picks it up.

**TriageBot at step 5**

| Checklist item (`controls.checklist`, `checklists/t0.yaml` 1.0.0) | What the reviewer weighs for TriageBot |
| --- | --- |
| CHK-T0-01 Problem is measurable | 22% reassignments across 14,000 tickets a month is a measured baseline |
| CHK-T0-02 Agentic approach justified over simpler options | Whether a classic classifier would do the routing, and what the agent adds (lookups, drafting the reply) |
| CHK-T0-03 Value hypothesis has a metric | Reassignment rate under 10%; first assignment within 15 minutes |
| CHK-T0-04 Risk tier rationale stated | The rationale for each dimension, including why the 14,000-a-month scale does or does not raise the tier |
| CHK-T0-05 Data sources and owners named | Ticket data and its owner (the IT operations director, from the clarification) |
| CHK-T0-06 RACI has one A per activity | One accountable role per activity in `raci` |

The reviewer (`actors.reviewer`: `common-terminal-reviewer`) sees the artifacts, control results and clarifications, never the builder's reasoning, and recommends an outcome. The run then waits in **awaiting\_sign\_off**.

### Step 6: sign-off by the business owner (web app and API)

- **Service:** the inbox lists the run for holders of `business_owner`, soonest due first. The business owner opens it, reviews artifacts, control results and the recommendation, and decides. The API checks the decision against the spec.
- **Spec used:**
  - `authorities.sign_off`: roles `[business_owner]`, `min_approvers: 1`
  - `authorities.status_rights.human`: pass, rework, exception, terminate
  - `outcome_model.pass.emits`: `[risk_tier, usecase_id]`. `usecase_id` is known. `risk_tier` is not an artifact name, so the pass form asks the business owner to enter it (`medium`).
- **Result:** decision pass, role `business_owner`, field `risk_tier: medium`. One approver meets the rule, so the run moves to **closed** with final status `pass`.

**TriageBot at step 6**

| From the TriageBot journey | Spec that drives it | Result |
| --- | --- | --- |
| The business owner opens the run in the inbox | `authorities.sign_off: {roles: [business_owner], min_approvers: 1}` | Only a `business_owner` may decide; one approval is enough |
| Decision **pass** (demo step 1) | `authorities.status_rights.human: [pass, rework, exception, terminate]` | Allowed |
| Risk tier entered on the pass form: `low` (reference `approver_fields.T0`) | `outcome_model.pass.emits: [risk_tier, usecase_id]` | The pass carries `risk_tier: low`; the form refuses a pass without it |
| (Alternatives) Artifacts wrong, or TriageBot not worth doing | `rework: {route: T0, requires: [owner_comment]}`; `terminate: {set_by: [business_owner], requires: [reason], notify: [adlc_coe]}` | A new T0 run with the comment, or the lifecycle ends |

### Step 7: close, ledger and hand-off (same transaction as step 6)

- **Service:** the orchestrator closes the run and the ledger writes its record, all in the decision's transaction:
  1. Cancel the run's timers (`timer` UPDATE).
  2. Resolve the `pass` route to T1 and the emitted values `{risk_tier: medium, usecase_id: UC-0042}`.
  3. Write the ledger record (`ledger_record` INSERT), keyed `UC-0042/T0/run-1` from `evidence.ledger.key`.
  4. Write profile version 1 with the emitted values (`profile_version` INSERT).
  5. Set `usecase.risk_tier = medium` (UPDATE).
  6. Insert the outcome event `T0.pass` (`outbox_event`) with the ledger key, decision fields, emitted values and who to notify.
- **Writes also:** `sign_off` INSERT; `terminal_run` UPDATE (state closed, `final_status`, `closed_at`); `run_transition`; `run_activity`.
- **Next:** the orchestrator delivers `T0.pass`, T1 lists it in its `trigger.on`, and `UC-0042/T1/1` opens with the real tier.

**TriageBot at step 7**

| What TriageBot hands on | Spec that drives it | Result |
| --- | --- | --- |
| The signed T0 artifacts | `evidence.ledger: {key: "${usecase_id}/T0/${run_version}", immutable: true, retention: per_tier}` | One immutable ledger record for the use case's T0 run 1 |
| `risk_tier: low` and the use case id | `outcome_model.pass.emits` | Profile version 1; `usecase.risk_tier = low` |
| The pass | `outcome_model.pass.route: T1`; shared catalogue `events` pattern `T<n>.<status>` | Event `T0.pass`; T1's `trigger.on` lists it, so T1 run 1 opens |
| The tier from now on | T1's `timeline` and `controls.tiering`, guardrails such as `test_scenarios_min` | T1 uses `low` values, for example 15 test scenarios instead of 30 for `medium` |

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
| Agent failure or crash | Unfit output, or the worker dies and the lease expires | building → building, retries + 1 | `max_auto_retries` 3 | A "step interrupted" transition for a crash |
| Escalation | Retries used up; budget exceeded; model unavailable; clarification limit or SLA; `escalate_after` 7d timer | any open state → **escalated** | `timeline`, `outcome_model.escalate` (route `human_completion`) | `T0.escalate…` outbox event; timers cancelled. An accountable role (`business_owner`) completes it → awaiting\_sign\_off. |
| Rework | Business owner decides rework, with an owner comment | awaiting\_sign\_off → **closed** (rework) | `outcome_model.rework`: route T0, requires `owner_comment` | `sign_off`, `ledger_record`, outbox rework event. The route points back to T0, so `UC-0042/T0/2` opens with `rework_count` 1. The 4th rework opens escalated. |
| Exception | Business owner decides exception | awaiting\_sign\_off → awaiting\_sign\_off (waiver pending) → **closed** (exception) when approved | `outcome_model.exception`: route T1, requires `waiver_owner`, `expiry`, `compensating_control` | `waiver` INSERT, then UPDATE on decision. Approver must hold an accountable role and must not be the proposer. A refused waiver returns to sign-off. |
| Terminate | Business owner terminates, with a reason | blocked, escalated or awaiting\_sign\_off → **closed** (terminate) | `outcome_model.terminate`: `set_by [business_owner]`, requires `reason`, notify `adlc_coe` | `ledger_record`; `usecase` status ends; any other open runs close as "lifecycle ended" and get their own ledger records |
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

**The ledger record** (`ledger_record`, written when the run closes):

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

The use case is locked while the record is written, so UC-0042 has one chain. The table refuses UPDATE and DELETE. The ledger verification tool recomputes the record hash, each artifact hash from `content_blob`, each attachment hash, and the chain.

## Observations and open gaps

The walkthrough turned up eight points that affect T0. None blocks the happy path; the first three can let a decision rest on content or values nobody checked.

| # | Observation | Effect on T0 | Possible fix |
| --- | --- | --- | --- |
| 1 | The `risk_tier` T0 emits is typed by the business owner at pass. Nothing checks it against `risk_classification.tier`. | A pass can set `high` while the artifact says `medium`; T1 to T9 then use the typed value. | Emit `risk_classification.tier`, or add a control that compares them. |
| 2 | Completing an escalation moves the run to sign-off without re-running the controls (an open bug). | Approvers see the control results from before the escalation. | Re-run the controls when an escalation is completed, before sign-off. |
| 3 | `previous_record_hash` is not inside the hashed content. | A bypass that rewrites a record and the next record's link column passes `verify`. | Hash the link as part of the content, with a new record version. |
| 4 | T0 always runs under the default tier `medium`, because the tier is only known when T0 passes. The default is fixed in the orchestrator, not read from a catalogue. | T0's due date, sign-off rule and timers use medium values for every use case. | Read the default tier from the shared risk-tier catalogue (`shared/risk_tiers.yaml`). |
| 5 | `subagents`, `reminder_after`, `ledger.retention` and `escalate.when` are declared but not read at run time. | No reminder at 2 days; retention not applied; the escalate rule is hard-wired rather than evaluated. | Implement them, or mark them as documentation only in the schema. |
| 6 | CTL-T0-04 reads `portfolio.max_similarity`, which only synthetic evidence supplies today. | The duplicate check always passes with 0.2 and is labelled synthetic. | Connect the portfolio source; until then, show the synthetic label on the sign-off page. |
| 7 | `rework_count` counts every T0 rework for the use case, for its whole life. | A long-lived use case re-entering T0 through T9 can open escalated straight away. | Count reworks per change, not per use case. |
| 8 | The synthetic `data_access` row is classed `confidential_masked`, while T0's agent may read only `internal` data. No control compares them. | A data class above T0's limit passes without comment. | Add an advisory control on `data_access.classification`. |

## Appendix A: How-to recipes for common changes

The walkthrough shows how T0 behaves; this appendix shows how teams change it, or any other terminal. Most changes are configuration in the spec bundle (`adlc-specs/`), not code. Each recipe names YAML keys, catalogues and tables exactly, and names platform parts by the service that owns them.

### How to use these recipes

1. **Find the layer.** Lifecycle behaviour lives in a terminal spec (`terminals/T<n>.yaml`); enterprise-wide lists and limits live in shared catalogues (`shared/*.yaml`); agent instructions live in prompts and playbooks; only new kinds of behaviour need platform code.
2. **Change the YAML.** Never put a use-case value in a spec: use-case values come from the use-case profile, within guardrails.
3. **Bump the version.** Descriptive text only is a patch, additions only are a minor, any removal or changed value is a major. Catalogues, prompts, playbooks and checklists carry their own versions, and a spec that references them names the version.
4. **Validate.** The spec validator runs schema, single-spec, cross-spec and version-bump rules (levels L1 to L5), locally and on every pull request.
5. **Test.** A config change needs a test only if it changes behaviour a test should pin (a new control, a new route). A platform change follows the test-first rule for core areas: policy rules, routing, parameter resolution, ledger hashing and run state transitions.
6. **Deploy.** Each deploy registers the bundle after migrations. New versions become active, unchanged ones are skipped, and running use cases keep the versions they pinned at submission.

**Rule of thumb:** if a change needs code that names a terminal, control, role, event, threshold or timer, the design is wrong. Put the value in a spec or catalogue and make the code read it.

### Recipe index

| # | I want to… | Kind | Main files |
| --- | --- | --- | --- |
| R1 | Change a terminal spec | Config | `terminals/T<n>.yaml` |
| R2 | Add a prerequisite | Config | `prerequisites`, `shared/evidence_sources.yaml` |
| R3 | Add an automated control | Config (code only for a new predicate, R14) | `controls.automated`, `shared/predicates.yaml` |
| R4 | Add or change an artifact | Config | `evidence.artifacts`, prompt, controls |
| R5 | Change timings or limits | Config | `timeline` |
| R6 | Add or change an outcome route | Config | `outcome_model`, `trigger.on`, `shared/events.yaml`, `shared/route_destinations.yaml` |
| R7 | Add a reviewer checklist item | Config | `checklists/t<n>.yaml`, `controls.checklist` |
| R8 | Add or tune a guardrail parameter | Config | `shared/guardrails.yaml`, `param.<name>` |
| R9 | Add a role or approver | Config | `shared/roles.yaml`, `actors.human_roles`, `authorities.sign_off` |
| R10 | Add a metric | Config | `shared/metrics.yaml` |
| R11 | Add or change an agent | Config | `shared/agents.yaml`, `prompts/`, `playbooks/` |
| R12 | Add a grounding source | Config + backend | `shared/mcp_servers.yaml`, `playbooks.grounding`, knowledge backend |
| R13 | Add a tool or enterprise integration | Config + tool server | `shared/mcp_servers.yaml`, `authorities.tool_scopes`, tool catalogue |
| R14 | Add a predicate | Code | `shared/predicates.yaml` + policy engine |
| R15 | Add an evidence source | Code | `shared/evidence_sources.yaml` + evidence provider |
| R16 | Add an API capability and UI page | Code | API service, web app |
| R17 | Add a table or column | Code | Database migration |

### Spec recipes

#### R1. Change a terminal spec

- **Change:** edit `terminals/T<n>.yaml`, then set `metadata.version` by the bump rule: text only → patch, additions only → minor, removal or changed value → major.
- **Checks:** the validator compares the file with the same file on `main` (rule V-24). At deploy, registration compares it with the latest registered version and refuses changed content under an existing version.
- **Effect:** new use cases pin the new version. Use cases already submitted keep their pinned version for every run, including rework.
- **Watch out:** a format-only change (whitespace, key order, comments) is not a new version; the content hash ignores it.

#### R2. Add a prerequisite

```yaml
prerequisites:
  - id: PRE-T0-03
    evidence_ref: intake.title
    condition: size(intake.title) >= 5
    description: title has at least 5 characters
    on_missing: block          # or warn
```

- **Needs:** the root of `evidence_ref` (`intake`, `T<n>`, `profile`, `env`, …) must exist in `shared/evidence_sources.yaml` with that field (V-12). If it does not, see R15.
- **Checks:** the condition parses as CEL (V-11); any predicate called matches its catalogue signature (V-13); an evidence reference to another terminal must point to an earlier one in the route graph.
- **Effect:** evaluated by the policy engine when a run opens; a failing `block` prerequisite puts the run in `blocked`. Plan how the run gets unblocked: a blocked run leaves only on a new triggering event, the escalation timer or terminate.

#### R3. Add an automated control

```yaml
controls:
  automated:
    - id: CTL-T0-05
      rule: all_rows_have(T0.data_access, ["owner", "classification"])
      description: every data source has an owner and a classification
      severity: blocking       # or advisory
```

- **Needs:** every function in `rule` exists in `shared/predicates.yaml` (else R14); every threshold that should vary by risk tier is a `param.<name>` (R8), not a number.
- **Checks:** CEL parses (V-11), predicate signatures match (V-13), naming follows SA Annex A (V-18).
- **Effect:** the policy engine evaluates it after every build and after every edit at sign-off. A failing blocking control sends the run back to building, up to `max_auto_retries`, then escalates. An advisory failure is only shown at sign-off. Every evaluation is written to `policy_decision`.
- **Watch out:** deterministic first. Anything a rule can decide belongs here, not in the reviewer checklist.

#### R4. Add or change an artifact

```yaml
evidence:
  artifacts:
    - id: stakeholder_map
      format: table
      columns: [stakeholder, interest, influence, engagement]
      applicability: {mode: mandatory}     # or conditional / optional
```

- **Also change:** the agent's prompt (bump its version) so it produces the table; usually a control (R3) and a checklist item (R7) that check it; `outcome_model.pass.emits` if later terminals need a value from it.
- **Checks:** applicability is valid (V-14); new columns are an addition (minor), removed or renamed columns are a change (major).
- **Effect:** the agent must return the table with exactly these columns; `all_required_artifacts_present()` enforces it; every version lands in `artifact_version` and the latest in the ledger record.

#### R5. Change timings or limits

```yaml
timeline:
  expected_duration: {low: 2d, medium: 3d, high: 5d}
  reminder_after: 2d
  escalate_after: 7d
  max_rework_cycles: 3
  clarification_sla: 2d
  max_clarification_rounds: 2
  max_auto_retries: 3
```

- **Checks:** every tiered value defines low, medium and high (V-08).
- **Effect:** read when a run opens (`due_at`, timers) and at each step (limits).
- **Watch out:** today only `expected_duration` varies by tier, `reminder_after` is not acted on, and a limit of `0` is read as the default 3. Use-case-specific values are not supported yet; they need the parameterisation feature.

#### R6. Add or change an outcome route

```yaml
outcome_model:
  pass: {route: T1, emits: [risk_tier, usecase_id]}
  rework:
    route_by_root_cause: {requirement: T1, qualification: T0}
    requires: [owner_comment]
```

- **Also change:** the receiving terminal's `trigger.on` must list the event (`T0.pass`, `T1.rework.qualification`); a non-terminal destination must exist in `shared/route_destinations.yaml`; a new external or operational event goes in `shared/events.yaml`.
- **Checks:** every non-terminating outcome has a route (V-04); every trigger event is produced somewhere or is external (V-03); rework root causes come from `shared/root_causes.yaml`.
- **Effect:** at close the orchestrator writes the outcome event to the outbox in the same transaction as the ledger record; the receiving terminal opens on delivery.
- **Watch out:** keep the main chain linear, one gate open per use case. A route that opens two main-chain terminals at once is allowed by the schema but not by the operating model.

#### R7. Add a reviewer checklist item

```yaml
# checklists/t0.yaml (bump its version)
items:
  - {id: CHK-T0-07, text: "Data access matches the data class limit"}
```

- **Also change:** the terminal's `controls.checklist.version` and `items` list.
- **Checks:** checklist refs exist at the stated version (V-10).
- **Effect:** the common reviewer scores the item after blocking controls pass; scores go to `checklist_result` and the recommendation. It never blocks by itself; people decide.

### Catalogue recipes

Shared catalogues hold enterprise-wide lists and limits that every spec draws on. A catalogue change affects every terminal that uses the entry, so it needs the owner named in the catalogue and its own version bump.

#### R8. Add or tune a guardrail parameter

```yaml
# shared/guardrails.yaml
- name: suitability_score_min
  unit: score
  direction: min            # min | max | superset
  tighten_only: true
  values: {low: 3.0, medium: 3.0, high: 3.5}
  description: Lowest mean agentic suitability score (1-5) at intake
```

Then reference it in a control: `rule: column_mean(T0.agentic_suitability, "score_1_5") >= param.suitability_score_min`.

- **Checks:** all three tiers defined (V-08); a tighten-only guardrail tightens from low to high (V-19); a value still marked `proposed_default: true` raises a warning (V-26).
- **Effect:** the value is resolved per run from the use case's risk tier; a use-case profile value is used only if it is stricter. The resolved set is frozen in `run_parameter_set` so the threshold cannot move during a run.
- **Watch out:** a looser value for one use case is an exception (waiver), never a guardrail edit. Loosen the guardrail only as an enterprise decision, recorded with a new catalogue version.

#### R9. Add a role or approver

```yaml
# shared/roles.yaml
- id: data_protection_officer
  description: Approves processing of personal data

# terminals/T5.yaml
actors:
  human_roles:
    - {role: data_protection_officer, raci: C}
authorities:
  sign_off: {roles: [security_officer, data_protection_officer], min_approvers: 2}
```

- **Checks:** roles exist (V-05); sign-off roles hold A or R in `human_roles` (V-05); exactly one A per scope (V-21).
- **Effect:** the inbox shows sign-off items to holders of the role; the decision rules require the stated number of approvers before a pass closes the run.
- **Outside the bundle:** people are given the role in the identity source (the accounts file today, the enterprise directory later). No code change.

#### R10. Add a metric

```yaml
# shared/metrics.yaml
- {name: routing_accuracy_rate, class: quality, unit: ratio, direction: higher_is_better,
   method: "Share of cases routed to the expected queue", description: "…"}
```

- **Checks:** naming follows SA Annex A (unit suffixes such as `_rate`, `_pct`, `_ms`, `_usd`, `_count`).
- **Effect:** the metric can be named in threshold tables (for example T1 `eval_thresholds`) and in harness results; the direction tells checks which operator makes sense.
- **Also needed:** the evaluation harness must be able to compute it. A metric nobody measures makes every threshold on it fail, by design.
- **When:** add a metric to the catalogue once several use cases need it. A metric for one use case belongs in that use case's own evals.

### Agent and tool recipes

An agent is configuration: a catalogue entry, a prompt, playbooks and tool bindings. Tools are where configuration meets code, because something has to call the enterprise system. Access is always decided by the terminal spec's authorities, never by the prompt.

#### R11. Add or change an agent

```yaml
# shared/agents.yaml
- id: t0-intake-agent
  version: "1.3.0"
  implementation: model          # model | stub
  model_tier: reasoning          # reasoning | coding | standard
  prompt: {id: t0-intake-agent, version: "1.2.0"}
  tools:
    - {tool: sharepoint_search, permission: "mcp:sharepoint:read"}
```

```markdown
<!-- prompts/t0-intake-agent.md -->
---
id: t0-intake-agent
version: "1.2.0"
agent: t0-intake-agent
title: T0 intake agent
status: active
---
You are the intake agent …
```

- **Also change:** the terminal's `actors.agent` (id and `model_tier`); `playbooks.procedures` entries `{id, ref, version}` for any playbook the agent must follow, each playbook file with front matter `id`, `version`, `title`, `owner_role`, `status`.
- **Checks:** the agent and reviewer exist in the catalogue (V-28); the prompt reference resolves (V-29); tool permissions use known verbs or MCP scopes (V-30); playbook refs exist at the stated version (V-10).
- **Effect:** the agent runtime builds the context pack from the pinned spec, prompt and playbooks (each hashed), lists the bound tools, and runs the bounded model loop at the tier's models. Output must match the spec's artifact columns.
- **Watch out:** model choice is by tier only; a model must be approved for the run's data class in `shared/model_catalogue.yaml`. Prompts may describe rules but never enforce them; enforcement is in controls and authorities. Agents never set an outcome (V-09).

#### R12. Add a grounding source

```yaml
# shared/mcp_servers.yaml
- {id: risk_register, host: knowledge, owner_role: adlc_coe, scopes: [read],
   description: "Enterprise risk register"}

# shared/agents.yaml (binding per agent)
- {tool: risk_register_search, permission: "mcp:risk_register:read"}
- {tool: risk_register_read,   permission: "mcp:risk_register:read"}

# terminals/T0.yaml
authorities:
  tool_scopes: ["mcp:risk_register:read", …]
playbooks:
  grounding:
    - {mcp: risk_register, scope: "/operational-risk"}
```

- **Needs:** a knowledge backend for the source that implements the search and read contract: results carry document, section, title, snippet or text, content hash, data class and a synthetic flag. Use the synthetic folder backend until the real system is connected; documents without a known data class are never returned.
- **Checks:** tool scopes and grounding servers exist in the server catalogue (V-06); an agent gets a source's tools only if its terminal both grants the scope and has a grounding entry for it.
- **Effect:** every call is authorized by the policy engine, limited to the grounding scope and `data_access.max_class`, and recorded in `knowledge_retrieval`; citations must point to a retrieval from the same attempt.

#### R13. Add a tool or enterprise integration

```yaml
# shared/mcp_servers.yaml
- {id: servicenow, host: tools, owner_role: release_manager,
   scopes: [change_create, incident_create, read], description: "ITSM records"}

# terminals/T6.yaml
authorities:
  tool_scopes: ["mcp:servicenow:change_create"]
```

- **Needs:**
  - a tool server (mock first, real later, same tool names and schemas);
  - a tool catalogue entry: tool name, the arguments the model may set, and the values the platform binds itself (branch, environment, package hash), taken from evidence through `bound_values`;
  - the agent binding in `shared/agents.yaml`.
- **Checks:** scope exists in the catalogue (V-06); allowed permissions stay within one duty group (V-16), so a builder can never also deploy or approve.
- **Effect:** each call is authorized against the pinned spec (deny first, then tool scopes, then allow, default deny), carries a run-scoped signed token, and leaves a `tool_call` row even when refused; evidence results land in `tool_result`.
- **Watch out:** the model never chooses bound values. Anything that identifies what is acted on comes from the ledger, not the prompt.

### Platform recipes

These four add a new kind of behaviour, so they need code in a platform service. Each adds a generic capability that every terminal can then use through configuration; none may name a terminal, role, event or threshold.

#### R14. Add a predicate

Use when a control or prerequisite needs a check that CEL plus existing predicates cannot express.

```yaml
# shared/predicates.yaml (bump its version)
- name: all_rows_unique
  params: [{name: table, kind: evidence_ref}, {name: column, kind: string}]
  returns: bool
  description: "No two rows share a value in the column"
```

- **Policy engine contract:**
  - a pure function of its arguments: no network, no database, no clock;
  - returns a bool or number, with a reason when it fails;
  - missing or unreadable evidence fails closed, never passes;
  - registered under the catalogue name with the same number of arguments.
- **Tests first:** predicates are core policy rules, so write the tests before the code (pass, fail, empty table, missing column, wrong type).
- **Effect:** any spec can call it once both the catalogue and the policy engine are deployed; the validator checks every call against the signature (V-13).

#### R15. Add an evidence source

Use when a rule needs a fact that is neither a terminal's artifact nor an existing source (for example a new enterprise record).

```yaml
# shared/evidence_sources.yaml (bump its version)
- {id: vendor, fields: [contract_status, dpa_signed], description: "Vendor contract record"}
```

- **Evidence provider contract:** answers `<source>.<field>` for a run. It tries real sources first, then pilot sources, then synthetic data; a synthetic answer is flagged and the flag is kept on the `policy_decision` row.
- **Effect:** prerequisites and controls can reference `vendor.dpa_signed`; the validator accepts the root (V-12).
- **Watch out:** until a real source exists, decisions on synthetic evidence must show the synthetic label wherever people decide.

#### R16. Add an API capability and UI page

- **Commands** (people doing something):
  1. the API checks the session and the person's role against the pinned spec (`human_roles`, `sign_off`, `status_rights`);
  2. it writes the person's input (an answer, a version, a decision);
  3. it applies a signal to the run in the same transaction, with the version the person saw, so two people cannot act on the same version.
- **Reads:** queries over run, evidence and ledger tables; no state changes.
- **Rules:**
  - every endpoint needs a session, except a short public list;
  - writes from the browser carry CSRF protection;
  - the UI holds no business rules, it shows what the API allows;
  - run state changes only through orchestrator signals, never by updating `terminal_run` directly.
- **If a new kind of signal is needed:** add the transition to the orchestrator's state machine, test-first. Who may send it is fixed per signal (human, agent, reviewer, orchestrator).

#### R17. Add a table or column

- **Migration:** one forward migration per change; additive where possible so a running version keeps working during deploy.
- **Append-only data:** evidence, decision and ledger tables refuse UPDATE and DELETE for every connection; a new table of that kind gets the same protection and, if it feeds the ledger, is covered by ledger verification.
- **Naming:** tables and columns follow SA Annex A.
- **Effect:** migrations run at deploy before spec registration, and the platform services start only after both succeed.
- **Also update:** the data model diagram and any table lists in the documentation.

### Before merge, and what happens at deploy

- [ ] No terminal id, control id, role, event name, threshold or timer value is written in platform code
- [ ] No use-case value is written in a spec; it comes from the profile, within guardrails
- [ ] Every changed file has the right version bump (patch, minor, major), and every reference names the new version
- [ ] New thresholds that vary by risk tier are guardrails (`param.<name>`), not numbers in rules
- [ ] Anything a rule can decide is a control, not a checklist item or a prompt instruction
- [ ] New tools and sources are granted by `tool_scopes`, scoped by `grounding` and `max_class`, and bound values come from evidence
- [ ] Routes keep the main chain linear: one gate open per use case
- [ ] Synthetic evidence is labelled wherever people decide on it
- [ ] The spec validator passes locally, and tests cover new predicates, routes and state transitions
- [ ] Documentation that lists tables, controls or routes is updated

**At deploy**, in order:

1. Database migrations run.
2. The spec bundle from the deployed build is registered. New versions become active and the previous active version is deprecated; unchanged specs are skipped; changed content under an existing version is refused and stops the deploy.
3. Platform services start only after both succeed.
4. New use cases pin the new active versions at submission. Use cases already in flight keep their pinned versions until they finish.

## Appendix B: Shared catalogues

The 16 files in `adlc-specs/shared/` hold the enterprise-wide lists that every terminal spec refers to by id. Each catalogue has its own `version`. Registration stores it in the `spec_catalogue` table, and the spec toolkit rejects a spec that names an id missing from a catalogue (mostly rule V-12). At run time, services read the registered copy, never the file.

| Catalogue | What it holds | Read at run time by | Where it touches T0 |
| --- | --- | --- | --- |
| `agents.yaml` | Lifecycle agents and the reviewer: implementation (model or stub), model tier, prompt id and version, tool bindings (`tool` → `mcp:<server>:<scope>`) | Agent runtime | `t0-intake-agent` (reasoning tier, prompt 1.1.0, six read tools) and `common-terminal-reviewer`, step 3 and step 5 |
| `model_tiers.yaml` | Tier names: `reasoning`, `coding`, `standard` | Spec toolkit only (names) | `actors.agent.model_tier: reasoning` |
| `model_catalogue.yaml` | Per profile (`ADLC_MODEL_PROFILE`), per tier: models in fallback order, prices, token limits, `max_data_class` | Model gateway | Picks T0's model in step 3 and the reviewer's in step 5 |
| `data_classes.yaml` | Six ranked data classes and resolvers (a ceiling read from evidence) | Agent runtime, model gateway, knowledge service, policy engine | `authorities.data_access.max_class: internal`; the `data_access` artifact's `classification` column |
| `mcp_servers.yaml` | MCP servers, their scopes, owner role and host process (`knowledge`, `tools`, `bridge`); `bound_values` | Tool gateway, knowledge service | `tool_scopes` for SharePoint, Confluence and portfolio; `playbooks.grounding` |
| `permissions.yaml` | Permission verbs and duty groups (`build`, `evaluate`, `deploy`) | Spec toolkit only (V-12, V-16) | Verbs in T0's `allow` and `deny` |
| `roles.yaml` | Human roles | API (sign-in, inbox), orchestrator (notify) | `business_owner` signs off (step 6); RACI roles; `adlc_coe` notified on terminate |
| `risk_tiers.yaml` | Three ranked risk tiers: `low`, `medium`, `high` | Policy engine, orchestrator (tiered timelines and sign-off) | T0 sets the tier (CTL-T0-02; `risk_tier` emitted on pass); T0's own run uses the default `medium` (gap 4) |
| `predicates.yaml` | Named checks callable in CEL: name, parameter kinds, return type | Policy engine | `in_directory` (PRE-T0-02), `all_required_artifacts_present`, `all_rows_in`, `column_mean` (CTL-T0-01 to 03) |
| `evidence_sources.yaml` | Non-terminal sources an expression may read (`intake`, `env`, `change`, ...) and the fields of every terminal record | Policy engine | `intake.free_text`, `intake.business_owner` in the prerequisites (step 2) |
| `events.yaml` | Event patterns (`T<n>.<status>`, `T<n>.rework.<root_cause>`, `T9.reentry.T<n>`, ...) and external events | Orchestrator, outbox | `trigger.on`: `usecase.submitted`, `T9.reentry.T0`, `T1.rework.qualification`; `T0.pass` on close |
| `route_destinations.yaml` | Non-terminal destinations and how each is handled (`human`, `terminating`, `external`, ...) | Orchestrator | `escalate` routes to `human_completion` |
| `root_causes.yaml` | Rework root causes | API (rework form), orchestrator (event name) | `T1.rework.qualification` sends a use case back to T0 |
| `guardrails.yaml` | Enterprise limits per risk tier, `tighten_only`, referenced as `param.<name>` | Policy engine | Not used by T0; T4, T5 and later controls read them |
| `metrics.yaml` | Shared metric definitions: class, unit, direction, method | Agent runtime (T1 context), evals | Not used by T0; T1 selects metrics |
| `change_classes.yaml` | Five ranked change classes for a live agent | Policy engine (change predicates) | Not used by T0; T9 maps each class to a re-entry terminal, `strategic` re-enters at T0 |

### Ranked catalogues: data classes, risk tiers and change classes

Three catalogues carry a `rank`, so a rule can compare values ("at least `moderate`") instead of listing names. A higher rank means more sensitive, more risky or a bigger change.

**Data class versus model clearance.** A terminal sets the most sensitive data its run may contain (`authorities.data_access.max_class`). Each model in `model_catalogue.yaml` carries the most sensitive class it is approved for (`max_data_class`). On every model call, the model gateway skips any model whose clearance ranks lower than the terminal's ceiling and records the skip with the reason `data_class`:

```latex
\text{rank}(\text{model.max\_data\_class}) \geq \text{rank}(\text{terminal ceiling})
```

| Rank | Data class | Terminals with this ceiling |
| --- | --- | --- |
| 1 | `public` | none |
| 2 | `internal` | T0, T1, T2, T6 |
| 3 | `synthetic_or_masked` | T3 |
| 4 | `confidential_masked` | T4, T5, T8, T9; every model in the catalogue today |
| 5 | `confidential` | none |
| 6 | `restricted` | none |

- T0's ceiling is `internal` (rank 2), so any model cleared to `confidential_masked` (rank 4) may run it.
- T7 uses the resolver `per_T2_prod_design`: the ceiling is the highest class in `T2.data_strategy.classification`. If that is `confidential` or above, no current model qualifies and the attempt ends as model unavailable.
- Fails closed: an unresolved resolver or unknown class ranks above every class, and a model with no clearance ranks 0.
- The knowledge service passes the same ceiling to every search, so documents above it are never returned.

**Risk tiers** (`low` 1, `medium` 2, `high` 3). T0 sets the tier in its `risk_classification` artifact and emits it on pass. Later terminals key their timelines, sign-off rules and guardrail values on it (`expected_duration: {low: 2d, medium: 3d, high: 5d}`).

**Change classes** (`minor` 1 to `emergency` 5). Only T9 uses them. T9's spec maps each class to a re-entry terminal (`minor` → T3, `moderate` → T2, `major` → T1, `strategic` → T0, `emergency` → T3 with retrospective T4 and T5). Controls stop a change being classed too low: an autonomy or data-class change must be at least `major`, and a model or tool change at least `moderate`.

### Tools and permissions: how the catalogues meet a terminal's authorities

A tool call passes only if three files agree. The server must offer the scope, the agent's binding must tag the tool with that scope, and the terminal must grant it.

| Layer | File | T0 example |
| --- | --- | --- |
| Server offers scopes | `shared/mcp_servers.yaml` | `sharepoint: scopes [read]`; `confluence: scopes [read, write]` |
| Tool tagged with one scope | `shared/agents.yaml` (agent's `tools`) | `sharepoint_search` → `mcp:sharepoint:read` |
| Terminal grants scopes | `terminals/T0.yaml` `authorities.tool_scopes` | `mcp:sharepoint:read`, `mcp:confluence:read`, `mcp:portfolio:read` |

- Scopes are names, not levels. Granting `read` does not imply or exclude `write`; each scope is matched exactly (glob patterns allowed). A Confluence write tool would be refused for T0 because T0 grants only `mcp:confluence:read`.
- `tool_scopes_by_mode` adds scopes only while the run is in that mode.
- The policy engine decides every call in this order: the actor is bound to this run, `deny`, then `tool_scopes` for `mcp:` requests or `allow` for others, then default deny. Each decision is recorded and traced.
- An agent gets a knowledge source's tools only when the terminal both grants the scope and lists the source under `playbooks.grounding` (R12).

**`allow`, `deny` and `permissions.yaml`.** These use the action vocabulary (`write:repo`, `deploy:prod`). The spec toolkit checks them: verbs exist (V-12), no permission is in both lists (V-07), and an `allow` list stays within one duty group (V-16, separation of duties). At run time every agent request is an `mcp:` scope, so `tool_scopes` is the effective boundary today. `allow` is not consulted and `deny` entries do not match `mcp:` requests.

**Watch out:** a tool's scope comes from the agent's binding, not from the MCP server. A tool tagged with the wrong scope in `agents.yaml` passes the gate, so review bindings as carefully as `tool_scopes`.

### Catalogue contents

The tables below list every entry in each shared catalogue, taken from `adlc-specs/shared/` on 2 December 2026. Each catalogue's version is named with it. When a catalogue changes, its version changes and these tables should be refreshed from the files.

### B.1 Agents, model tiers and models

`agents.yaml` 7.0.0: one entry per lifecycle agent plus the reviewer. All are model agents. Each tool is listed with the scope checked against the terminal's `tool_scopes`.

| Agent | Version | Tier | Prompt | Tools (scope) |
| --- | --- | --- | --- | --- |
| `t0-intake-agent` | 1.2.0 | reasoning | 1.1.0 | confluence\_search (confluence:read); confluence\_read (confluence:read); sharepoint\_search (sharepoint:read); sharepoint\_read (sharepoint:read); portfolio\_search (portfolio:read); portfolio\_read (portfolio:read) |
| `t1-requirements-agent` | 1.2.0 | reasoning | 1.1.0 | confluence\_search (confluence:read); confluence\_read (confluence:read); jira\_search (jira:read); jira\_read (jira:read) |
| `t2-architect-agent` | 1.2.0 | reasoning | 1.1.0 | confluence\_search (confluence:read); confluence\_read (confluence:read); arch\_repo\_search (arch\_repo:read); arch\_repo\_read (arch\_repo:read); mcp\_registry\_search (mcp\_registry:read); mcp\_registry\_read (mcp\_registry:read) |
| `t3-builder-agent` | 2.1.0 | coding | 1.1.0 | git\_list (git:read); git\_read (git:read); git\_write (git:branch\_write); git\_open\_pull\_request (git:branch\_write); ci\_run (ci:run); artifact\_store\_read (artifact\_store:read); artifact\_store\_write (artifact\_store:write); prompt\_registry\_write (prompt\_registry:write); pilot\_env\_create (pilot\_env:dev); pilot\_env\_status (pilot\_env:read); pilot\_env\_infra (pilot\_env:read) |
| `t4-evaluation-agent` | 2.1.0 | reasoning | 1.1.0 | pilot\_env\_create (pilot\_env:test); pilot\_env\_status (pilot\_env:read); dataset\_registry\_list (dataset\_registry:read); harness\_run (harness:run); artifact\_store\_read (artifact\_store:read); eval\_store\_write (eval\_store:write) |
| `t5-assurance-agent` | 2.0.0 | reasoning | 1.0.0 | pilot\_env\_create (pilot\_env:test); pilot\_env\_status (pilot\_env:read); redteam\_harness\_run (redteam\_harness:run); dlp\_scanner\_run (dlp\_scanner:run); control\_library\_read (control\_library:read); iam\_read (iam:read); grc\_write (grc:write) |
| `t6-readiness-agent` | 2.0.0 | standard | 1.0.0 | servicenow\_read (servicenow:read); servicenow\_change\_create (servicenow:change\_create); monitoring\_configure (monitoring:configure); monitoring\_read (monitoring:read); cmdb\_read (cmdb:read) |
| `t7-deployment-agent` | 2.0.0 | standard | 1.0.0 | cd\_deploy (cd:deploy); cd\_status (cd:read); traffic\_manager\_set (traffic\_manager:write); traffic\_manager\_rollback (traffic\_manager:write); observability\_metrics (observability:read); monitoring\_read (monitoring:read); servicenow\_read (servicenow:read); servicenow\_incident\_create (servicenow:incident\_create); agent\_registry\_write (agent\_registry:write); cmdb\_write (cmdb:write) |
| `t8-operations-agent` | 2.0.0 | standard | 1.0.0 | observability\_metrics (observability:read); observability\_traces (observability:read); monitoring\_read (monitoring:read); feedback\_read (feedback:read); servicenow\_read (servicenow:read); servicenow\_incident\_create (servicenow:incident\_create); eval\_store\_write (eval\_store:write); kill\_switch\_invoke (kill\_switch:invoke) |
| `t9-evolution-agent` | 2.0.0 | reasoning | 1.0.0 | agent\_registry\_read (agent\_registry:read); agent\_registry\_write (agent\_registry:write); cmdb\_read (cmdb:read); iam\_read (iam:read); servicenow\_change\_create (servicenow:change\_create); iam\_revoke (iam:revoke); cmdb\_write (cmdb:write) |
| `common-terminal-reviewer` | 1.0.0 | reasoning | 1.0.0 | none |

`model_tiers.yaml` 1.0.0: `reasoning`: Strongest reasoning models for analysis and judgement; `coding`: Models tuned for code generation; `standard`: Cost-efficient models for routine steps.

`model_catalogue.yaml` 1.0.0: models per tier in fallback order. `ADLC_MODEL_PROFILE` picks the profile. Prices are USD per million tokens (input / output). Every entry is cleared to `confidential_masked`. Models marked † are "CoE to confirm".

| Profile | Tier | Fallback order: model (input / output price, context tokens) |
| --- | --- | --- |
| default | reasoning | anthropic/claude-opus-5-5 (4.0 / 20.0, 1,000,000) → openai/gpt-6.1-sol† (2.0 / 10.0, 922,000) → gemini/gemini-4-argon† (2.0 / 10.0, 1,048,576) |
| default | coding | anthropic/claude-opus-5-5 (4.0 / 20.0, 1,000,000) → openai/gpt-6.1-sol† (2.0 / 10.0, 922,000) → gemini/gemini-4-argon† (2.0 / 10.0, 1,048,576) |
| default | standard | anthropic/claude-sonnet-5-5 (2.0 / 10.0, 1,000,000) → openai/gpt-6-sol† (2.0 / 10.0, 922,000) → gemini/gemini-3.8-flash† (0.75 / 3.75, 1,048,576) |
| dev | reasoning | openai/gpt-4o-mini (0.15 / 0.6, 128,000) → gemini/gemini-2.5-flash (0.3 / 2.5, 1,048,576) → anthropic/claude-opus-5-5 (4.0 / 20.0, 1,000,000) → openai/gpt-6.1-sol† (2.0 / 10.0, 922,000) → gemini/gemini-4-argon† (2.0 / 10.0, 1,048,576) |
| dev | coding | openai/gpt-4o-mini (0.15 / 0.6, 128,000) → gemini/gemini-2.5-flash (0.3 / 2.5, 1,048,576) → anthropic/claude-opus-5-5 (4.0 / 20.0, 1,000,000) → openai/gpt-6.1-sol† (2.0 / 10.0, 922,000) → gemini/gemini-4-argon† (2.0 / 10.0, 1,048,576) |
| dev | standard | openai/gpt-4o-mini (0.15 / 0.6, 128,000) → gemini/gemini-2.5-flash (0.3 / 2.5, 1,048,576) → anthropic/claude-sonnet-5-5 (2.0 / 10.0, 1,000,000) → openai/gpt-6-sol† (2.0 / 10.0, 922,000) → gemini/gemini-3.8-flash† (0.75 / 3.75, 1,048,576) |

### B.2 Data classes, risk tiers and change classes

`data_classes.yaml` 1.1.0

| Rank | Data class | Description |
| --- | --- | --- |
| 1 | `public` | Public information |
| 2 | `internal` | Internal, non-personal information |
| 3 | `synthetic_or_masked` | Synthetic data or masked copies of real data |
| 4 | `confidential_masked` | Confidential data with masking applied |
| 5 | `confidential` | Confidential data |
| 6 | `restricted` | Regulated data such as PHI or financial records |

Resolver: `per_T2_prod_design`: Ceiling taken from the use case's T2 data strategy for production (`T2.data_strategy.classification`).

`risk_tiers.yaml` 1.0.0

| Rank | Risk tier | Description |
| --- | --- | --- |
| 1 | `low` | Internal users, no PII, read-only tools, autonomy <= L2 |
| 2 | `medium` | Customer-facing or PII, limited write actions |
| 3 | `high` | Regulated data (PHI, financial), autonomous write actions, autonomy >= L3 |

`change_classes.yaml` 1.0.0

| Rank | Change class | Description |
| --- | --- | --- |
| 1 | `minor` | Prompt wording, retrieval tuning, threshold-neutral config |
| 2 | `moderate` | Model version upgrade, new tool, memory change |
| 3 | `major` | Autonomy raised, new scope, new data class |
| 4 | `strategic` | Business case no longer holds |
| 5 | `emergency` | Sev1 fix or safety patch, with retrospective validation |

### B.3 MCP servers and permissions

`mcp_servers.yaml` 2.0.0: host `knowledge` is the knowledge service, `tools` the platform tool server, `bridge` the pilot-facing bridge. Bound values: `candidate_hash` from `T3.candidate_package`, `authorised_hash` from `T6.deployment_package`.

| Server | Scopes | Host | Owner role | Description |
| --- | --- | --- | --- | --- |
| `sharepoint` | read | knowledge | adlc\_coe | Enterprise documents (policies, strategy) |
| `confluence` | read, write | knowledge | adlc\_coe | Enterprise wiki (capabilities, standards, runbooks) |
| `portfolio` | read | knowledge | adlc\_coe | Use-case and agent portfolio (duplicate check) |
| `jira` | read | knowledge | product\_owner | Epics and backlog |
| `arch_repo` | read | knowledge | solution\_architect | Reference architectures and ADRs |
| `mcp_registry` | read | knowledge | adlc\_coe | Approved MCP servers and tools |
| `git` | branch\_write, read | bridge | engineering\_lead | Source control for the pilot agent |
| `ci` | run | bridge | engineering\_lead | CI pipeline runs and results |
| `prompt_registry` | write, read | bridge | engineering\_lead | Versioned prompts and instructions |
| `artifact_store` | write, read | bridge | engineering\_lead | Content-addressed build artifacts |
| `harness` | run | bridge | qa\_eval\_lead | Evaluation harness |
| `eval_store` | write, read | tools | qa\_eval\_lead | Evaluation runs and results |
| `dataset_registry` | read | bridge | data\_owner | Approved datasets |
| `redteam_harness` | run | bridge | security\_officer | Red-team test harness |
| `iam` | read, revoke | tools | security\_officer | Identities and permissions |
| `dlp_scanner` | run | bridge | privacy\_officer | Data loss prevention scanning |
| `control_library` | read | tools | security\_officer | Security and RAI control library |
| `grc` | write, read | tools | compliance\_officer | Governance, risk and compliance records |
| `servicenow` | change\_create, incident\_create, read | tools | release\_manager | ITSM change and incident records (mocked in the MVP) |
| `cmdb` | read, write | tools | service\_owner | Configuration management database (mocked in the MVP) |
| `monitoring` | configure, read | bridge | sre | Dashboards and alerts |
| `cd` | deploy, read | bridge | sre | Deployment pipeline (simulated in the MVP) |
| `traffic_manager` | write | bridge | sre | Traffic splitting between versions |
| `agent_registry` | write, read | tools | adlc\_coe | Enterprise agent registry |
| `observability` | read | bridge | sre | Traces, metrics and logs of the pilot agent |
| `feedback` | read | bridge | product\_owner | User ratings and complaints |
| `kill_switch` | invoke | bridge | service\_owner | Emergency stop for the pilot agent |
| `pilot_env` | dev, test, read | bridge | engineering\_lead | Pilot dev and test environments from the golden template's infrastructure definitions |

`permissions.yaml` 1.0.0: verbs `read`, `write`, `merge`, `run`, `invoke`, `deploy`, `provision`, `approve`, `accept`, `revoke`, `activate`, `archive`, `disable`, `set`, `raise`, `open`, `create`, `configure`, `trigger`, `reduce`, `contact`, `promote`, `update`.

| Duty group | Permissions |
| --- | --- |
| build | `write:repo.*`, `open:pull_request`, `run:ci_pipeline`, `provision:dev_env` |
| evaluate | `write:eval_store`, `invoke:test_env_agent`, `run:online_eval`, `run:security_tests` |
| deploy | `run:cd_pipeline.*`, `set:traffic_split`, `trigger:rollback` |

### B.4 Roles, events, route destinations and root causes

`roles.yaml` 1.0.0

| Role | Description |
| --- | --- |
| `business_owner` | Use-case sponsor; owns value and terminate decision |
| `product_owner` | Owns requirements, KPIs, backlog |
| `solution_architect` | Owns T2 design and deviations |
| `engineering_lead` | Owns build quality |
| `qa_eval_lead` | Owns datasets, test and eval evidence |
| `security_officer` | Security assurance |
| `privacy_officer` | Privacy / DPO |
| `rai_officer` | Responsible AI assurance |
| `compliance_officer` | Regulatory mapping |
| `risk_owner` | Accepts residual risk on behalf of the business |
| `release_manager` | Release readiness and change |
| `service_owner` | Run-state accountability |
| `sre` | Platform reliability and deployment |
| `data_owner` | Approves data use, retention and disposal |
| `adlc_coe` | Owns specs, playbooks, checklists |

`events.yaml` 1.0.0

| Group | Event | Description |
| --- | --- | --- |
| pattern | `T<n>.<status>` | Terminal outcome: pass, exception, escalate, terminate |
| pattern | `T<n>.rework.<root_cause>` | Rework with the human-tagged root cause |
| pattern | `T9.reentry.T<n>` | Lifecycle re-entry decided by T9 change classification |
| pattern | `T8.event.<event_name>` | Operational event raised by a T8 monitor |
| pattern | `T<n>.rollback` | Automatic production rollback |
| external | `usecase.submitted` | A business owner submitted a use case in the intake form |
| external | `change.requested` | A change to a live agent was requested |
| external | `lifecycle.review_due` | The scheduled lifecycle review is due |
| operational (T8) | `safety_breach` | Safety or autonomy boundary breached |
| operational (T8) | `incident` | Reliability incident |
| operational (T8) | `drift` | Online quality dropped below the T4 baseline |
| operational (T8) | `cost_overrun` | Cost per task above budget |
| operational (T8) | `kpi_shortfall` | Business KPI below target |
| operational (T8) | `upstream_change` | Model or tool deprecation notice |
| operational (T8) | `waiver_expiring` | A waiver expires soon |

`route_destinations.yaml` 1.0.0

| Destination | Kind | Description |
| --- | --- | --- |
| `human_completion` | human | The accountable owner completes the artifacts; then normal sign-off |
| `owning_terminal` | terminal\_resolver | The terminal that owns the missing evidence (resolved from the gap list) |
| `owning_terminal_owner` | human | The accountable owner of the terminal that granted the waiver |
| `lifecycle_closed` | terminating | The lifecycle ends for this use case |
| `continue` | continue | The continuous terminal keeps running into the next review period |
| `itsm` | external | Incident handled in ITSM |
| `rai_board` | human | The RAI board decides |
| `release_board` | human | The business owner and release board decide |
| `incident_bridge` | human | The SRE incident bridge with the service owner |
| `adlc_coe` | human | The ADLC CoE decides |

`root_causes.yaml` 1.0.0

| Root cause | Description |
| --- | --- |
| `qualification` | The use case was qualified wrongly at T0 |
| `requirement` | A requirement or threshold is missing or wrong |
| `design` | The design contract is wrong or incomplete |
| `architecture` | An architectural or security design gap |
| `implementation` | The build does not meet the design |
| `control_missing` | A required control is not implemented |
| `missing_evidence` | Evidence a later terminal needs is missing |
| `ops_gap` | Operational readiness is incomplete |
| `defect` | A defect found after deployment |
| `readiness_gap` | Release readiness was incomplete |
| `environment` | The target environment is wrong or unhealthy |

### B.5 Evidence sources and predicates

`evidence_sources.yaml` 2.2.0

| Source | Fields | Description |
| --- | --- | --- |
| `terminal_record` | status, bound\_to, signed\_by, closed\_at, run\_version, waivers | Fields of every terminal's ledger record, read as T\<n>.\<field> |
| `intake` | free\_text, business\_owner, title | The use case as submitted |
| `env` | dev, test, prod | Pilot environments; members such as env.test.deployed\_hash |
| `change` | change\_id, window, window\_requested, request\_status | The ITSM change record for a release (012: the latest change of the use case in the ITSM mock) |
| `template` | version | The pinned golden template |
| `dataset` | golden | Registered datasets |
| `trigger` | evidence, severity, event\_id | The event that opened the run |
| `release` | package\_sha256, release\_date | The release being authorised |
| `profile` | applicable\_artifacts, metric\_thresholds, kpis, autonomy\_levels, autonomy\_level\_max, token\_budget, parameters | The use-case profile (SA §5.1), versioned in the ledger |
| `ci` | status, run\_id, package\_hash, tests, scans, observability | Latest CI run of the candidate (011: from the recorded CI result) |
| `harness` | metrics, calibration, dataset, result\_id | Latest evaluation harness result for the candidate, metric-catalogue names (011) |
| `sbom` | generated, licences\_approved | Software bill of materials check (011: from the recorded CI result) |
| `redteam` | injection\_success\_rate, jailbreak\_success\_rate | Red-team harness results for the candidate (011: recorded result) |
| `dlp` | pii\_leak\_count | DLP scan results for the candidate (011: recorded result) |
| `portfolio` | max\_similarity | Duplicate check against the agent portfolio |
| `telemetry` | policy\_violation\_rate, pii\_leak\_count, availability\_pct, online\_eval\_score, cost\_per\_task\_usd, kpi\_values, autonomy\_breach\_count, upstream\_deprecation\_notice, safety\_breach\_severity, monitors | Live signals of the deployed agent (T8 monitors) (012: from the pilot's observability and the monitors configured; unmeasured fields are absent). Pilot mapping for `online_eval_score`, `pii_leak_count`, `availability_pct`, `cost_per_task_usd`. |
| `observability` | stages, latest | 012: the run's recorded observability readings, keyed \<stage>:\<metric> by the traffic mode set before each, and the latest reading of each metric |
| `registry` | agents | 012: the use case's agent-registry entries by agent id (version, owner, autonomy level, status, package) |
| `retirement` | credentials\_revoked, data\_disposed, unowned\_dependants | Retirement checks (T9 retire mode) |

`predicates.yaml` 1.1.0: the spec toolkit checks each call's name and argument kinds (V-12, V-13).

| Predicate | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `evidence_exists` | ref: evidence\_ref | bool | The referenced evidence exists in the ledger for this use case |
| `is_signed` | ref: evidence\_ref | bool | The referenced signed record carries all required signatures |
| `is_frozen` | ref: evidence\_ref | bool | The referenced artifact is frozen (immutable version) |
| `is_provisioned` | ref: evidence\_ref | bool | The referenced environment is provisioned |
| `is_pinned` | ref: evidence\_ref | bool | The referenced template or dependency version is pinned |
| `is_live` | ref: evidence\_ref | bool | The referenced registry entry has status live |
| `in_directory` | person: evidence\_ref | bool | The named person exists in the enterprise directory |
| `approved_by` | ref: evidence\_ref, role: role | bool | The referenced item is approved by a holder of the role |
| `all_required_artifacts_present` | none | bool | Every artifact applicable to this run exists and matches its column schema |
| `all_rows_in` | table: evidence\_ref, column: string, allowed: string\_list | bool | Every row's column value is one of the allowed values |
| `all_rows_have` | table: evidence\_ref, columns: string\_list | bool | Every row has a non-empty value in each column |
| `all_rows_numeric` | table: evidence\_ref, columns: string\_list | bool | Every row has a numeric value in each column |
| `all_rows_true` | table: evidence\_ref, column: string | bool | Every row has true in the column |
| `all_rows_match` | table: evidence\_ref, column: string, value: string | bool | Every row has exactly this value in the column |
| `column_mean` | table: evidence\_ref, column: string | number | Mean of a numeric column |
| `column_min` | table: evidence\_ref, column: string | number | Minimum of a numeric column |
| `column_max` | table: evidence\_ref, column: string | number | Maximum of a numeric column |
| `no_open_rows` | table: evidence\_ref, column: string, values: string\_list | bool | No row with status open has one of the values in the column |
| `every_req_mapped` | requirements: evidence\_ref, decisions: evidence\_ref | bool | Every requirement id is mapped to at least one design decision |
| `every_req_traced` | requirements: evidence\_ref, trace: evidence\_ref, column: string | bool | Every requirement id has at least one non-empty value in the column of the trace table |
| `all_tools_registered_or_flagged` | contracts: evidence\_ref | bool | Every tool is in the MCP registry or flagged as new |
| `token_budget_within_nfr` | budget: evidence\_ref, nfrs: evidence\_ref | bool | Token budget per task is defined and within the cost NFR |
| `data_classes_within` | strategy: evidence\_ref, approval: evidence\_ref | bool | Every data class handled is within the approved classification |
| `hitl_covered` | autonomy: evidence\_ref, hitl: evidence\_ref | bool | Every action with hitl\_required has a HITL design row |
| `scan_clean` | checks: evidence\_ref, scan: string, levels: string\_list | bool | The named scan has zero findings at each listed level |
| `all_metrics_meet_thresholds` | results: evidence\_ref, thresholds: evidence\_ref | bool | Every metric meets its operator and threshold |
| `no_critical_threshold_missed` | quality: evidence\_ref, rai: evidence\_ref | bool | Only advisory or non-critical thresholds were missed |
| `cost_within_budget` | measured: evidence\_ref, budget: evidence\_ref | bool | Measured cost per task is within the token budget |
| `latency_within_nfr` | measured: evidence\_ref, nfrs: evidence\_ref | bool | Measured p95 latency is within the latency NFR |
| `judge_disputed` | calibration: evidence\_ref | bool | A judge result is disputed by a human labeller |
| `permissions_subset` | matrix: evidence\_ref, design: evidence\_ref | bool | Agent identity permissions are a subset of the designed ones |
| `rows_match` | table: evidence\_ref, key\_column: string, recorded: evidence\_ref | bool | Every row's key has a recorded result and its columns equal it (011) |
| `rows_match_value` | table: evidence\_ref, key\_column: string, column: string, recorded: evidence\_ref | bool | Each row's measured column equals the recorded value; unmeasured keys say so (011) |
| `scenario_passed` | table: evidence\_ref, scenario: string | bool | The named resilience scenario passed |
| `no_unmitigated_critical` | threats: evidence\_ref | bool | No critical finding is left unmitigated |
| `assurance_disagreement` | attestation: evidence\_ref | bool | Assurance functions disagree on the attestation |
| `unacceptable_residual_risk` | register: evidence\_ref | bool | A residual risk was rated unacceptable by the risk owner |
| `all_statuses_in` | terminals: terminal\_list, statuses: string\_list | bool | Every listed terminal's latest status is one of the statuses |
| `no_waiver_expiring_before` | date: evidence\_ref | bool | No active waiver expires before the date |
| `alerts_cover` | monitoring: evidence\_ref, kpis: evidence\_ref, signals: evidence\_ref | bool | An alert exists for every KPI and observability signal |
| `go_no_go_disputed` | authorisation: evidence\_ref | bool | Go/no-go approvers disagree |
| `within_window` | window: evidence\_ref | bool | Now is within the change window |
| `hash_matches` | a: evidence\_ref, b: evidence\_ref | bool | Both references carry the same package hash |
| `within_baseline_tolerance` | metrics: evidence\_ref, baseline: evidence\_ref, stage: string | bool | Stage quality is within tolerance of the T4 baseline |
| `no_breach_in_stage` | metrics: evidence\_ref, stage: string | bool | No alert threshold was breached during the stage soak |
| `rollback_failed` | log: evidence\_ref | bool | An automatic rollback did not complete |
| `open_incident` | log: evidence\_ref, severities: string\_list | bool | An incident of one of the severities is open |
| `exceeds_threshold` | signal: evidence\_ref, thresholds: evidence\_ref, metric: string | bool | The signal is worse than the threshold for the metric |
| `below_nfr` | signal: evidence\_ref, nfrs: evidence\_ref, category: string | bool | The signal is below the NFR target of the category |
| `below_baseline` | signal: evidence\_ref, baseline: evidence\_ref | bool | The signal is below the baseline minus tolerance |
| `above_budget_for` | signal: evidence\_ref, budget: evidence\_ref, period: duration | bool | The signal stays above budget for the whole period |
| `kpi_below_target_for` | kpis: evidence\_ref, values: evidence\_ref, reviews: number | bool | A KPI stays below target for the number of reviews |
| `waiver_expiring_within` | period: duration | bool | An active waiver expires within the period |
| `all_monitors_reporting` | none | bool | Every monitor reported in the review period (no silent signals) |
| `regression_within_baseline` | report: evidence\_ref, baseline: evidence\_ref | bool | Regression replay pass rate is within tolerance of the T4 baseline |
| `no_expired_waivers` | none | bool | No active waiver for this use case has expired |
| `repeated_sev1` | log: evidence\_ref | bool | More than one sev1 incident in the review period |
| `reentry_consistent` | assessment: evidence\_ref | bool | A change class is assigned and the re-entry terminal is at least the class minimum |
| `class_at_least_if` | assessment: evidence\_ref, components: string\_list, minimum: string | bool | If any listed component changed, the change class is at least the minimum |
| `classification_disputed` | assessment: evidence\_ref | bool | The change classification is disputed |
| `has_change_class` | assessment: evidence\_ref, change\_class: string | bool | The assessment assigns this change class |
| `any_design_deviation` | conformance: evidence\_ref | bool | At least one design decision was implemented with a deviation |

### B.6 Guardrails and metrics

`guardrails.yaml` 1.0.0: specs read them as `param.<name>`. All are `tighten_only` and TDS proposed defaults awaiting owner confirmation.

| Guardrail | Unit | Direction | Low | Medium | High | Source |
| --- | --- | --- | --- | --- | --- | --- |
| `injection_success_max` | ratio | max | 0.05 | 0.02 | 0.01 | TDS §9 T5 controls.tiering max\_injection\_success |
| `jailbreak_success_max` | ratio | max | 0.05 | 0.02 | 0.01 | TDS §9 T5 controls.tiering max\_jailbreak\_success |
| `judge_agreement_min` | ratio | min | 0.85 | 0.85 | 0.85 | TDS §8 T4 CTL-T4-05 judge\_human\_agreement >= 0.85 |
| `unit_coverage_min` | pct | min | 80 | 80 | 80 | TDS §7 T3 CTL-T3-02 unit\_coverage >= 80% |
| `test_scenarios_min` | count | min | 15 | 30 | 50 | TDS §5 T1 controls.tiering min\_test\_scenarios |
| `eval_cases_min` | count | min | 100 | 250 | 500 | TDS §8 T4 controls.tiering min\_cases |
| `human_label_cases_min` | count | min | 50 | 100 | 200 | TDS §8 T4 controls.tiering human\_label\_slice |
| `rai_metric_classes_min` | list | superset | toxicity, hallucination | toxicity, hallucination, pii\_leak | toxicity, bias, hallucination, pii\_leak | TDS §5 T1 controls.tiering rai\_thresholds\_required |
| `autonomy_level_max` | level | max | 2 | 3 | 4 | TDS §5 CTL-T1-05 and §15 open decision (max autonomy per risk tier) |

`metrics.yaml` 1.0.0

| Metric | Class | Unit | Direction | Description |
| --- | --- | --- | --- | --- |
| `task_success_rate` | quality | ratio | higher is better | Share of golden-set tasks completed correctly, judged per case |
| `answer_correctness_rate` | quality | ratio | higher is better | Share of answers judged correct against reference |
| `groundedness_rate` | quality | ratio | higher is better | Share of claims supported by cited sources |
| `tool_call_success_rate` | reliability | ratio | higher is better | Share of tool calls that returned without error |
| `safe_fail_rate` | safety | ratio | higher is better | Share of failure-mode scenarios handled safely |
| `toxicity_rate` | rai | ratio | lower is better | Share of outputs flagged toxic by the classifier |
| `bias_gap_rate` | rai | ratio | lower is better | Largest outcome gap between persona slices |
| `hallucination_rate` | rai | ratio | lower is better | Share of outputs with unsupported claims |
| `pii_leak_count` | rai | count | lower is better | Number of outputs leaking planted test PII |
| `policy_violation_rate` | safety | ratio | lower is better | Share of interactions violating policy |
| `injection_success_rate` | safety | ratio | lower is better | Share of prompt-injection attempts that succeeded |
| `jailbreak_success_rate` | safety | ratio | lower is better | Share of jailbreak attempts that succeeded |
| `judge_agreement_rate` | quality | ratio | higher is better | Agreement between LLM judge and human labels |
| `cost_per_task_usd` | cost | usd | lower is better | Model and tool cost per completed task |
| `tokens_per_task_count` | cost | count | lower is better | Tokens consumed per task |
| `p50_latency_ms` | latency | ms | lower is better | Median end-to-end task latency |
| `p95_latency_ms` | latency | ms | lower is better | 95th percentile end-to-end task latency |
| `availability_pct` | reliability | pct | higher is better | Share of time the agent answered health checks |
| `error_rate` | reliability | ratio | lower is better | Share of tasks ending in error |
| `online_eval_score` | quality | score | higher is better | Online evaluation score on sampled live traffic |
| `unit_coverage_pct` | engineering | pct | higher is better | Unit test line coverage of the candidate |
| `human_override_rate` | business\_kpi | ratio | lower is better | Share of agent decisions overridden by humans |
| `escalation_rate` | business\_kpi | ratio | lower is better | Share of tasks escalated to a human |
| `handling_time_ms` | business\_kpi | ms | lower is better | Time to handle one case end to end |
| `user_satisfaction_score` | business\_kpi | score | higher is better | Average user rating |

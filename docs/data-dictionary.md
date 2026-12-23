# Data dictionary: ADLC platform database

This describes every table, column and view in the platform database, and what each fixed value means. It matches migration `db/migrations/versions/0001_baseline.py`: 42 tables, 385 columns, 31 foreign keys and 5 views.

- **ER diagram:** [`docs/diagrams/adlc-database-er.drawio`](diagrams/adlc-database-er.drawio)
- **Fields inside the terminal YAML files:** `docs/terminal-design-spec.md`, Annex B
- **How the code uses the data:** [`docs/low-level-design.md`](low-level-design.md)

## How to read it

- **Required** says whether a value must be present. **Key** is `PK` for the primary key, `FK` for a link the database enforces, and `link` for one that only the code relies on.
- **Set by** shows where a list of values comes from: `database` means the database refuses anything else, `code` means the platform only writes these, and `specs` means they come from the registered specs and can grow without a database change.
- **Append-only** tables refuse updates and deletes, for every connection.

| Type | Stored as |
|---|---|
| `text` | Text |
| `integer`, `bigint` | Whole number |
| `numeric` | Decimal number |
| `boolean` | 0 or 1; the code reads false or true |
| `timestamptz` | Date and time in UTC, as ISO 8601 text |
| `date` | Date, `YYYY-MM-DD` |
| `jsonb` | JSON text |
| `uuid` | UUID text |

A hash is always written `sha256:` and 64 hexadecimal characters.

## Tables by area

| Area | Tables |
|---|---|
| [Specs](#specs) | [`spec_registry`](#spec_registry), [`spec_catalogue`](#spec_catalogue), [`spec_trigger`](#spec_trigger), [`spec_outcome_route`](#spec_outcome_route), [`spec_event_route`](#spec_event_route), [`spec_change_class`](#spec_change_class), [`spec_timeline`](#spec_timeline), [`playbook_registry`](#playbook_registry), [`prompt_registry`](#prompt_registry), [`usecase_spec_pin`](#usecase_spec_pin) |
| [Use cases](#use-cases) | [`usecase`](#usecase), [`profile_version`](#profile_version), [`sequence_counter`](#sequence_counter) |
| [Runs and decisions](#runs-and-decisions) | [`terminal_run`](#terminal_run), [`run_transition`](#run_transition), [`run_activity`](#run_activity), [`sign_off`](#sign_off), [`waiver`](#waiver), [`clarification_round`](#clarification_round), [`clarification_answer`](#clarification_answer), [`timer`](#timer) |
| [Events and health](#events-and-health) | [`outbox_event`](#outbox_event), [`processed_event`](#processed_event), [`dead_letter_action`](#dead_letter_action), [`orchestrator_heartbeat`](#orchestrator_heartbeat) |
| [Policy, agents and tools](#policy-agents-and-tools) | [`run_parameter_set`](#run_parameter_set), [`policy_decision`](#policy_decision), [`agent_attempt`](#agent_attempt), [`model_call`](#model_call), [`cost_alert`](#cost_alert), [`knowledge_retrieval`](#knowledge_retrieval), [`tool_call`](#tool_call), [`tool_result`](#tool_result), [`enterprise_record`](#enterprise_record) |
| [Evidence and ledger](#evidence-and-ledger) | [`artifact_version`](#artifact_version), [`content_blob`](#content_blob), [`artifact_attachment`](#artifact_attachment), [`file_object`](#file_object), [`artifact_citation`](#artifact_citation), [`checklist_result`](#checklist_result), [`ledger_record`](#ledger_record), [`verification_run`](#verification_run) |

## Specs

What each terminal must do, as registered by `adlc-spec register`. Design-time content; a use case is pinned to one version of each.

### spec_registry

One row per registered version of a terminal spec.

- **Written by:** `adlc-spec register`
- **Rules:** Only the status may change, and only forward. One active version per terminal. A version pinned by a use case cannot be retired. Never deleted.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `spec_registry_id` | `integer` | Yes | PK | Row number, used by the spec detail tables |
| `terminal_id` | `text` | Yes |  | Terminal the spec describes, `T` and a number, e.g. `T3` |
| `version` | `text` | Yes |  | Version of the spec, e.g. `4.0.0` |
| `status` | `text` | Yes |  | Life stage of this version |
| `schema_version` | `text` | Yes |  | Version of the YAML format the spec follows, e.g. `1.1.0` |
| `spec_yaml` | `text` | Yes |  | The spec file exactly as registered |
| `spec_json` | `jsonb` | Yes |  | The same spec as JSON, which the platform reads |
| `content_hash` | `text` | Yes |  | Hash of the content; a changed file needs a new version |
| `trigger_events` | `jsonb` | Yes |  | List of events that open this terminal |
| `emitted_events` | `jsonb` | Yes |  | List of events this terminal can raise |
| `registered_at` | `timestamptz` | Yes |  | When the version was registered |
| `deprecated_at` | `timestamptz` | No |  | When a newer version replaced it |
| `retired_at` | `timestamptz` | No |  | When it was retired |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `status` | `active` | Used for new use cases | database |
|  | `deprecated` | Replaced by a newer version; use cases pinned to it keep using it |  |
|  | `retired` | No longer usable. *Allowed, but never written today.* No command sets it |  |

### spec_catalogue

One row per registered version of a shared catalogue (roles, guardrails and so on).

- **Written by:** `adlc-spec register`
- **Rules:** Only the status may change, and only forward. One active version per catalogue. Never deleted.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `spec_catalogue_id` | `integer` | Yes | PK | Row number |
| `catalogue_name` | `text` | Yes |  | Which catalogue this is |
| `version` | `text` | Yes |  | Version of the catalogue |
| `status` | `text` | Yes |  | Life stage of this version |
| `content_json` | `jsonb` | Yes |  | The whole catalogue as JSON |
| `content_hash` | `text` | Yes |  | Hash of the content |
| `registered_at` | `timestamptz` | Yes |  | When the version was registered |
| `deprecated_at` | `timestamptz` | No |  | When a newer version replaced it |
| `retired_at` | `timestamptz` | No |  | When it was retired |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `catalogue_name` | `agents` | Agents, their prompts and tools | specs |
|  | `change_classes` | Sizes of change |  |
|  | `data_classes` | Data sensitivity levels |  |
|  | `events` | Allowed events |  |
|  | `evidence_sources` | What rules may read |  |
|  | `guardrails` | Limits per risk tier |  |
|  | `mcp_servers` | Approved tool servers |  |
|  | `metrics` | Metric definitions |  |
|  | `model_catalogue` | Approved AI models and prices |  |
|  | `model_tiers` | Types of model |  |
|  | `permissions` | Permission verbs |  |
|  | `predicates` | Functions rules may call |  |
|  | `risk_tiers` | Risk levels |  |
|  | `roles` | Human roles |  |
|  | `root_causes` | Reasons for rework |  |
|  | `route_destinations` | Special destinations |  |
| `status` | `active` | Used for new use cases | database |
|  | `deprecated` | Replaced by a newer version; use cases pinned to it keep using it |  |
|  | `retired` | No longer usable. *Allowed, but never written today.* No command sets it |  |

### spec_trigger

Which events open a terminal.

- **Written by:** `adlc-spec register`
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `spec_registry_id` | `bigint` | Yes | PK (part), FK → `spec_registry` | Spec version this trigger belongs to |
| `event_type` | `text` | Yes | PK (part) | Event that opens the terminal, e.g. `T2.pass` |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `event_type` | *list* | [Event types](#event-types) | specs |

### spec_outcome_route

Where a run goes for each outcome, as defined in the spec's outcome model.

- **Written by:** `adlc-spec register`
- **Rules:** Append-only. One route per spec version, outcome and root cause.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `spec_outcome_route_id` | `integer` | Yes | PK | Row number |
| `spec_registry_id` | `bigint` | Yes | FK → `spec_registry` | Spec version this route belongs to |
| `outcome_status` | `text` | Yes |  | Outcome the route applies to |
| `root_cause` | `text` | No |  | Rework cause the route applies to; empty when the route covers the outcome as a whole |
| `destination_kind` | `text` | Yes |  | How to read `destination` |
| `destination` | `text` | Yes |  | Where to go: a terminal, a special destination or a template; empty for `disabled` and `terminating` |
| `alternatives` | `jsonb` | Yes |  | Other destinations the decider may pick, e.g. `lifecycle_closed`. Default `[]` |
| `requires` | `jsonb` | Yes |  | Fields the decider must supply, e.g. `owner_comment`, `expiry`. Default `[]` |
| `recheck_at` | `jsonb` | Yes |  | Terminals where a waiver must be checked again. Default `[]` |
| `set_by` | `jsonb` | Yes |  | Roles that may choose this outcome; empty means the normal sign-off roles. Default `[]` |
| `notify` | `jsonb` | Yes |  | Roles to notify. Default `[]` |
| `condition` | `text` | No |  | Rule from the spec stating when this outcome applies |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `outcome_status` | `pass` | Accepted; moves on | database |
|  | `rework` | Sent back to fix a problem |  |
|  | `exception` | Goes on with an approved waiver |  |
|  | `escalate` | Handed to a named person or group |  |
|  | `terminate` | The use case is stopped |  |
| `root_cause` | *list* | [Root causes](#root-causes) | specs |
| `destination_kind` | `terminal` | A terminal, such as `T4` | database |
|  | `event` | An event to raise. *Allowed, but never written today.* |  |
|  | `special` | A named destination, see [Special destinations](#special-destinations) |  |
|  | `template` | Read from an artifact, e.g. the re-entry terminal chosen in T9 |  |
|  | `disabled` | This outcome is not allowed here |  |
|  | `terminating` | The lifecycle ends |  |
| `destination` | *list* | A terminal, or one of the [special destinations](#special-destinations) | specs |
| `set_by` | *list* | [Roles](#roles) | specs |
| `notify` | *list* | [Roles](#roles) | specs |

### spec_event_route

What to do when a live-operations event is raised, such as drift or a safety breach.

- **Written by:** `adlc-spec register`
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `spec_registry_id` | `bigint` | Yes | PK (part), FK → `spec_registry` | Spec version this route belongs to |
| `event_type` | `text` | Yes | PK (part) | Event being routed, e.g. `T8.event.drift` |
| `destination_kind` | `text` | Yes |  | How to read `destination` |
| `destination` | `text` | Yes |  | Where the event goes |
| `immediate` | `jsonb` | Yes |  | Actions to take at once, e.g. `reduce_autonomy_or_kill_switch`. Recorded on the run; not carried out by the router. Default `[]` |
| `then_destination` | `text` | No |  | Follow-on event raised when the condition holds, e.g. `T7.rollback` |
| `notify` | `jsonb` | Yes |  | Roles to notify. Default `[]` |
| `condition` | `text` | No |  | Rule that decides whether the follow-on event is raised |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `event_type` | *list* | [Event types](#event-types) | specs |
| `destination_kind` | `terminal` | A terminal, such as `T4` | specs |
|  | `special` | A named destination, see [Special destinations](#special-destinations) |  |
| `destination` | *list* | A terminal, or one of the [special destinations](#special-destinations) | specs |
| `notify` | *list* | [Roles](#roles) | specs |

### spec_change_class

How far back each class of change sends a live agent (defined by T9).

- **Written by:** `adlc-spec register`
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `spec_registry_id` | `bigint` | Yes | PK (part), FK → `spec_registry` | Spec version this class belongs to |
| `change_class` | `text` | Yes | PK (part) | Size or kind of the change |
| `reentry_terminal` | `text` | Yes |  | Terminal where the lifecycle starts again |
| `path` | `jsonb` | Yes |  | Terminals to go through, with any reduced scope, e.g. `T4.regression_only`. Default `[]` |
| `retrospective` | `jsonb` | Yes |  | Terminals to complete afterwards (emergency changes). Default `[]` |
| `within` | `text` | No |  | Time allowed for the retrospective work, e.g. `5d` |
| `alternative` | `text` | No |  | Other destination allowed, e.g. `lifecycle_closed` |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `change_class` | `minor` | Prompt wording, retrieval tuning, threshold-neutral config | specs |
|  | `moderate` | Model version upgrade, new tool, memory change |  |
|  | `major` | Autonomy raised, new scope, new data class |  |
|  | `strategic` | Business case no longer holds |  |
|  | `emergency` | Sev1 fix or safety patch, with retrospective validation |  |

### spec_timeline

Time limits and retry limits of a terminal, one row per risk tier.

- **Written by:** `adlc-spec register`
- **Rules:** Append-only. Durations are text, such as `2d`.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `spec_registry_id` | `bigint` | Yes | PK (part), FK → `spec_registry` | Spec version these limits belong to |
| `risk_tier` | `text` | Yes | PK (part) | Risk tier the limits apply to |
| `expected_duration` | `text` | No |  | Planned time for a run; sets the due date. Empty for a continuous terminal |
| `continuous` | `boolean` | Yes |  | Whether the terminal keeps running in review periods |
| `reminder_after` | `text` | Yes |  | When to remind people. **Stored, but no reminder is sent today** |
| `escalate_after` | `text` | No |  | Time after which an open run escalates |
| `escalate_at_window_end` | `boolean` | Yes |  | Whether escalation is tied to the end of the change window. **Stored, but not acted on today** |
| `max_rework_cycles` | `integer` | Yes |  | Reworks allowed before a run opens already escalated |
| `clarification_sla` | `text` | Yes |  | Time people have to answer a clarification |
| `max_clarification_rounds` | `integer` | Yes |  | Clarification rounds allowed before escalation |
| `max_auto_retries` | `integer` | No |  | Automatic rebuilds allowed before escalation; 3 when empty |
| `retirement_duration` | `text` | No |  | Planned time for a retirement run. **Stored, but not acted on today** |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `risk_tier` | `low` | Internal users, no PII, read-only tools, autonomy <= L2 | database |
|  | `medium` | Customer-facing or PII, limited write actions |  |
|  | `high` | Regulated data (PHI, financial), autonomous write actions, autonomy >= L3 |  |
| `continuous` | `true` | Keeps running; a new review run opens each period (T8) | specs |
|  | `false` | Runs once per opening |  |
| `escalate_at_window_end` | `true` | Escalates at the end of the change window (T7) | specs |
|  | `false` | Escalates after `escalate_after` |  |

### playbook_registry

Registered playbook versions. Agents refuse a playbook whose hash differs.

- **Written by:** `adlc-spec register`
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `playbook_registry_id` | `integer` | Yes | PK | Row number |
| `playbook_id` | `text` | Yes |  | Playbook ID: `PB-T<n>-<nn>` for a terminal, `PB-SH-<nn>` for shared |
| `version` | `text` | Yes |  | Version of the playbook |
| `path` | `text` | Yes |  | File path under `adlc-specs/` |
| `content_hash` | `text` | Yes |  | Hash of the file |
| `registered_at` | `timestamptz` | Yes |  | When it was registered |

### prompt_registry

Registered agent prompt versions. Agents refuse a prompt whose hash differs.

- **Written by:** `adlc-spec register`
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `prompt_registry_id` | `integer` | Yes | PK | Row number |
| `prompt_id` | `text` | Yes |  | Prompt ID, usually the agent's ID, e.g. `t3-builder-agent` |
| `version` | `text` | Yes |  | Version of the prompt |
| `path` | `text` | Yes |  | File path under `adlc-specs/` |
| `content_hash` | `text` | Yes |  | Hash of the file |
| `registered_at` | `timestamptz` | Yes |  | When it was registered |

### usecase_spec_pin

The spec version of each terminal that a use case follows for its whole life.

- **Written by:** Platform, when a use case is submitted
- **Rules:** One version per use case and terminal.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `usecase_id` | `text` | Yes | PK (part), link → `usecase` | Use case |
| `terminal_id` | `text` | Yes | PK (part), FK → `spec_registry` | Terminal |
| `version` | `text` | Yes | FK → `spec_registry` | Spec version the use case follows |
| `pinned_at` | `timestamptz` | Yes |  | When it was pinned |
| `pinned_reason` | `text` | Yes |  | Why it was pinned |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `pinned_reason` | `pinned at submit` | The versions active when the use case was submitted | code |

## Use cases

The use case, the values it has gathered so far, and the counters that number it.

### usecase

One row per submitted use case.

- **Written by:** Platform, at submission; tier and status change later
- **Rules:** Only the risk tier, status and closing time may change. Never deleted.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `usecase_id` | `text` | Yes | PK | Use case number, `UC-0001` to `UC-9999` |
| `name` | `text` | Yes |  | Title, 1 to 200 characters |
| `intake_text` | `text` | Yes |  | What the submitter wrote |
| `submitted_by` | `text` | Yes |  | Account name of the submitter |
| `risk_tier` | `text` | No |  | Risk tier, set when a run that emits it (T0) passes; empty until then. Rules use `medium` while it is empty |
| `status` | `text` | Yes |  | Whether the lifecycle is still going. Default `active` |
| `created_at` | `timestamptz` | Yes |  | When it was submitted |
| `closed_at` | `timestamptz` | No |  | When the lifecycle ended |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `risk_tier` | `low` | Internal users, no PII, read-only tools, autonomy <= L2 | database |
|  | `medium` | Customer-facing or PII, limited write actions |  |
|  | `high` | Regulated data (PHI, financial), autonomous write actions, autonomy >= L3 |  |
| `status` | `active` | The lifecycle is going on, including retirement | database |
|  | `terminated` | Ended by a terminate decision |  |
|  | `closed` | Ended normally, e.g. T9 chose `lifecycle_closed` |  |

### profile_version

The values a use case has gathered (thresholds, KPIs and so on), as a new version each time they grow.

- **Written by:** Platform, when a run closes with emitted values
- **Rules:** Append-only. A run uses the version that was current when it opened.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `usecase_id` | `text` | Yes | PK (part), FK → `usecase` | Use case |
| `version` | `integer` | Yes | PK (part) | Version number, from 1 |
| `profile_values` | `jsonb` | Yes |  | All values so far, merged |
| `source_run_id` | `text` | Yes | FK → `terminal_run` | Run that added the new values |
| `created_at` | `timestamptz` | Yes |  | When this version was written |

### sequence_counter

Last number used for use cases and waivers.

- **Written by:** Platform
- **Rules:** Cannot go past `max_value`.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `name` | `text` | Yes | PK | Which counter |
| `value` | `integer` | Yes |  | Last number given out |
| `max_value` | `integer` | Yes |  | Highest number allowed (9999) |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `name` | `usecase_seq` | Numbers use cases (`UC-…`) | code |
|  | `waiver_seq` | Numbers waivers (`WVR-…`) |  |

## Runs and decisions

One row per terminal run, with its history, human decisions, clarifications and timers.

### terminal_run

One row per attempt of a use case at a terminal. The central table, holding the current state.

- **Written by:** Orchestrator
- **Rules:** One open run per use case and terminal. A closed run is frozen. The identity never changes. Never deleted. `final_status` is set only when `state` is `closed`.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `run_id` | `text` | Yes | PK | Run ID, e.g. `UC-0001/T3/run-2` |
| `usecase_id` | `text` | Yes | FK → `usecase`, link → `profile_version` | Use case |
| `terminal_id` | `text` | Yes | link → `spec_registry` | Terminal |
| `run_number` | `integer` | Yes |  | Attempt number for this terminal, from 1 |
| `spec_version` | `text` | Yes | link → `spec_registry` | Spec version the run follows |
| `state` | `text` | Yes |  | Where the run is now |
| `return_state` | `text` | No |  | Where to go back to once a clarification is answered |
| `mode` | `text` | Yes |  | Why the run is being done |
| `trigger_event_id` | `uuid` | No | link → `outbox_event` | Event that opened the run |
| `trigger_event_type` | `text` | Yes |  | Type of that event |
| `trigger_context` | `jsonb` | Yes |  | Details passed on by that event, such as the comment and root cause. Default `{}` |
| `rework_count` | `integer` | Yes |  | How many times this terminal has been reworked. Default `0` |
| `auto_retries` | `integer` | Yes |  | Automatic rebuilds so far. Default `0` |
| `clarification_rounds` | `integer` | Yes |  | Clarification rounds so far. Default `0` |
| `artifacts` | `jsonb` | Yes |  | Latest content of every artifact. Default `{}` |
| `control_results` | `jsonb` | Yes |  | Latest result of every control: passed, blocking, reason. Default `[]` |
| `recommendation` | `jsonb` | No |  | The reviewer's recommendation: status, scores, findings, reason, root cause |
| `received_events` | `jsonb` | Yes |  | Further events that arrived while the run was open. Default `[]` |
| `pending_waiver_id` | `text` | No | link → `waiver` | Waiver waiting for approval; kept after approval |
| `escalation_trigger` | `text` | No |  | Why the run escalated |
| `escalation_destination` | `text` | No |  | Who the escalation goes to |
| `final_status` | `text` | No |  | How the run ended |
| `version` | `integer` | Yes |  | Change counter; a step's result is dropped if it has moved on. Default `0` |
| `lease_until` | `timestamptz` | No |  | Until when a worker holds this run for an automatic step |
| `opened_at` | `timestamptz` | Yes |  | When the run opened |
| `due_at` | `timestamptz` | No |  | When it is expected to finish |
| `closed_at` | `timestamptz` | No |  | When it closed |
| `profile_version` | `integer` | Yes | link → `profile_version` | Use case profile version the run uses; 0 when there is none yet. Default `0` |
| `approvals_after_sign_off_id` | `bigint` | No | link → `sign_off` | Approvals up to this sign-off no longer count, because an artifact was edited afterwards |
| `controls_pending` | `boolean` | Yes |  | Whether controls must run again before anyone can pass the run. Default `false` |
| `model_unavailable_since` | `timestamptz` | No |  | When the AI models became unavailable for this run |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `state` | `opened` | Just opened; prerequisites are being checked | database |
|  | `blocked` | A blocking prerequisite failed; waits for an event or a terminate decision |  |
|  | `building` | The agent is producing the artifacts |  |
|  | `awaiting_clarification` | Paused until a person answers questions |  |
|  | `checking` | Controls are running |  |
|  | `reviewing` | The reviewer agent is scoring the work |  |
|  | `awaiting_sign_off` | Waiting for people to decide |  |
|  | `escalated` | Automation has stopped; a person must complete the work or terminate |  |
|  | `closed` | Finished and frozen |  |
| `return_state` | `building` | The agent asked, so building starts again | code; the database allows any run state |
|  | `reviewing` | The reviewer asked, so the review starts again |  |
| `mode` | `evolve` | Normal work on the use case; the usual mode | database |
|  | `retire` | Opened by a terminate event, to retire a live agent |  |
| `trigger_event_type` | *list* | [Event types](#event-types) | specs |
| `escalation_trigger` | `rework_limit` | Reworked more often than allowed | database |
|  | `timer` | Open longer than allowed |  |
|  | `clarification_limit` | Too many clarification rounds |  |
|  | `clarification_sla` | Questions not answered in time |  |
|  | `retry_limit` | Too many automatic retries |  |
|  | `budget` | The agent used up its steps, tokens or time |  |
|  | `model_unavailable` | No AI model available for too long |  |
|  | `reviewer_failed` | The reviewer never gave a usable answer |  |
| `escalation_destination` | *list* | A terminal, or one of the [special destinations](#special-destinations) | specs |
| `final_status` | `pass` | Accepted; the next terminal opens | database |
|  | `rework` | Closed and sent back; the terminal that must fix it opens |  |
|  | `exception` | Closed with an approved waiver |  |
|  | `escalate` | Escalated. *Allowed, but never written today.* An escalated run stays open until a person acts |  |
|  | `terminate` | Stopped by a person, or closed because the use case ended |  |
| `controls_pending` | `true` | Controls must run again first; nobody can pass the run yet | code |
|  | `false` | Control results are up to date |  |

### run_transition

Every signal that changed a run, or was accepted by it.

- **Written by:** Orchestrator
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `run_transition_id` | `integer` | Yes | PK | Row number |
| `run_id` | `text` | Yes | FK → `terminal_run` | Run |
| `from_state` | `text` | No |  | State before; empty for the opening row |
| `to_state` | `text` | Yes |  | State after; may be the same as before |
| `signal_kind` | `text` | Yes |  | What happened |
| `actor_type` | `text` | Yes |  | Kind of actor |
| `actor_id` | `text` | Yes |  | Who: an account name, `agent:<run_id>`, `reviewer:<run_id>` or `orchestrator` |
| `reason` | `text` | No |  | Comment, cause or detail |
| `at` | `timestamptz` | Yes |  | When it happened |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `from_state`, `to_state` | `opened` | Just opened; prerequisites are being checked | database |
|  | `blocked` | A blocking prerequisite failed; waits for an event or a terminate decision |  |
|  | `building` | The agent is producing the artifacts |  |
|  | `awaiting_clarification` | Paused until a person answers questions |  |
|  | `checking` | Controls are running |  |
|  | `reviewing` | The reviewer agent is scoring the work |  |
|  | `awaiting_sign_off` | Waiting for people to decide |  |
|  | `escalated` | Automation has stopped; a person must complete the work or terminate |  |
|  | `closed` | Finished and frozen |  |
| `signal_kind` | `open` | The run was opened | code |
|  | `prerequisites_result` | Prerequisites were checked |  |
|  | `event_received` | Another event arrived; a blocked run checks again |  |
|  | `agent_result` | The agent finished an attempt |  |
|  | `controls_result` | Controls finished |  |
|  | `review_result` | The reviewer finished |  |
|  | `clarification_answered` | A person answered |  |
|  | `decide` | A person decided |  |
|  | `waiver_decision` | A waiver was approved or rejected |  |
|  | `escalation_completed` | A person completed an escalated run; it goes to sign-off |  |
|  | `timer` | A deadline passed |  |
|  | `open_escalated` | Opened already escalated, over the rework limit |  |
|  | `step_interrupted` | A worker stopped mid-step; the step is retried |  |
|  | `lifecycle_ended` | The use case ended, closing this run |  |
|  | `artifact_edited` | A person edited an artifact; earlier approvals no longer count |  |
|  | `controls_rechecked` | Controls ran again after an edit or an awaited action |  |
|  | `evidence_changed` | An awaited action happened, e.g. a change was approved |  |
| `actor_type` | `human` | A signed-in person | database |
|  | `agent` | The terminal's agent |  |
|  | `reviewer` | The reviewer agent |  |
|  | `orchestrator` | The platform itself |  |
|  | `system` | Another system. *Allowed, but never written today.* |  |

### run_activity

The timeline shown on screen: each step, who did it and how long it took.

- **Written by:** Orchestrator and inbox
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `run_activity_id` | `integer` | Yes | PK | Row number |
| `run_id` | `text` | Yes | FK → `terminal_run` | Run |
| `step` | `text` | Yes |  | Step of the run |
| `actor_type` | `text` | Yes |  | Kind of actor |
| `actor_id` | `text` | Yes |  | Who did it |
| `started_at` | `timestamptz` | Yes |  | When the step started |
| `ended_at` | `timestamptz` | Yes |  | When it ended |
| `outcome` | `text` | Yes |  | Result of the step |
| `detail` | `jsonb` | Yes |  | Extra facts, such as failed controls. Default `{}` |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `step` | `prerequisites` | Checking what must be ready | database |
|  | `build` | Agent producing artifacts |  |
|  | `controls` | Running controls |  |
|  | `review` | Reviewer scoring |  |
|  | `clarification` | A person answering questions |  |
|  | `sign_off` | Decisions, edits, notifications and proposed events |  |
|  | `waiver` | Deciding a waiver |  |
|  | `escalation` | Opening escalated, or completing an escalation |  |
|  | `close` | Closed because the use case ended |  |
|  | `route` | Opening a run or receiving an event |  |
|  | `timer` | A deadline passed |  |
| `actor_type` | `human` | A signed-in person | database |
|  | `agent` | The terminal's agent |  |
|  | `reviewer` | The reviewer agent |  |
|  | `orchestrator` | The platform itself |  |
|  | `system` | Another system. *Allowed, but never written today.* |  |
| `outcome` | *a run state* | State after the step, see `terminal_run.state`. Most rows | code |
|  | `opened` | Also used when the run opens |  |
|  | `stale` | Result dropped because the run had moved on |  |
|  | `deferred` | Waiting because no AI model was available |  |
|  | `notified` | A board or outside body was notified; it is not a gate |  |
|  | `event_route` | A live-operations event was routed |  |
|  | `event_confirmed` | A person confirmed an event the agent proposed |  |
|  | `event_dismissed` | A person dismissed it |  |

### sign_off

Each human decision on a run.

- **Written by:** Platform, when a person decides
- **Rules:** Append-only. A pass needs the number of approvers set in the spec.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `sign_off_id` | `integer` | Yes | PK | Row number |
| `run_id` | `text` | Yes | FK → `terminal_run` | Run |
| `role` | `text` | Yes |  | Role the person acted in |
| `person` | `text` | Yes |  | Account name |
| `decision` | `text` | Yes |  | What they decided |
| `comment` | `text` | No |  | Their comment; needed for rework and terminate |
| `root_cause` | `text` | No |  | Why rework is needed |
| `reason_differs` | `text` | No |  | Why they disagreed with the reviewer |
| `target_terminal` | `text` | No |  | Terminal that owns the missing evidence, when the route needs one |
| `fields` | `jsonb` | Yes |  | Other values supplied, such as `expiry`. Default `{}` |
| `signed_at` | `timestamptz` | Yes |  | When they decided |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `role` | *list* | [Roles](#roles) | specs |
| `decision` | `pass` | Approve | database |
|  | `rework` | Send back |  |
|  | `exception` | Ask for a waiver; a second person must approve |  |
|  | `terminate` | Stop the use case |  |
| `root_cause` | *list* | [Root causes](#root-causes) | specs |

### waiver

A request to go ahead despite a gap, with an expiry date and a second person's approval.

- **Written by:** Platform, on an exception decision
- **Rules:** Decided once. The approver must differ from the proposer. Never deleted.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `waiver_id` | `text` | Yes | PK | Waiver number, `WVR-0001` to `WVR-9999` |
| `run_id` | `text` | Yes | FK → `terminal_run` | Run it belongs to |
| `waiver_owner` | `text` | No |  | Who owns the gap |
| `compensating_control` | `text` | No |  | What reduces the risk meanwhile |
| `expiry` | `date` | No |  | Date it ends |
| `recheck_at` | `jsonb` | Yes |  | Terminals that must check it again. Default `[]` |
| `requires` | `jsonb` | Yes |  | All the values supplied with the request. Default `{}` |
| `status` | `text` | Yes |  | Where the request stands |
| `proposed_by` | `text` | Yes |  | Who asked |
| `decided_by` | `text` | No |  | Who decided, or `system:artifact-edited` when an edit withdrew it |
| `decision_comment` | `text` | No |  | Comment on the decision |
| `proposed_at` | `timestamptz` | Yes |  | When it was requested |
| `decided_at` | `timestamptz` | No |  | When it was decided |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `status` | `proposed` | Waiting for approval | database |
|  | `approved` | Approved; the run closed as an exception |  |
|  | `rejected` | Refused, or withdrawn because an artifact was edited |  |
|  | `expired` | Past its end date. *Allowed, but never written today.* Expiry is worked out from the `expiry` date |  |

### clarification_round

Questions an agent or the reviewer put to a person.

- **Written by:** Orchestrator
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `clarification_id` | `text` | Yes | PK | ID, e.g. `UC-0001/T1/run-1/clar-1` |
| `run_id` | `text` | Yes | FK → `terminal_run` | Run |
| `asked_by` | `text` | Yes |  | Who asked |
| `addressed_role` | `text` | Yes |  | Role that should answer |
| `questions` | `jsonb` | Yes |  | The questions |
| `looked_in` | `jsonb` | Yes |  | Where the agent already looked. Default `[]` |
| `asked_at` | `timestamptz` | Yes |  | When it was asked |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `asked_by` | `agent` | The terminal's agent, while building | database |
|  | `reviewer` | The reviewer agent |  |
| `addressed_role` | *list* | [Roles](#roles) | specs |

### clarification_answer

The answer to a clarification round.

- **Written by:** Platform, when a person answers
- **Rules:** Append-only. One answer per round.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `clarification_id` | `text` | Yes | PK, FK → `clarification_round` | Round being answered |
| `answered_by` | `text` | Yes |  | Account name |
| `answers` | `jsonb` | Yes |  | The answers |
| `answered_at` | `timestamptz` | Yes |  | When it was answered |

### timer

Deadlines waiting to fire.

- **Written by:** Orchestrator
- **Rules:** A timer is waiting while both `fired_at` and `cancelled_at` are empty.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `timer_id` | `integer` | Yes | PK | Row number |
| `run_id` | `text` | Yes | FK → `terminal_run` | Run |
| `kind` | `text` | Yes |  | What the timer is for |
| `due_at` | `timestamptz` | Yes |  | When it fires |
| `fired_at` | `timestamptz` | No |  | When it fired |
| `cancelled_at` | `timestamptz` | No |  | When it was cancelled |
| `created_at` | `timestamptz` | Yes |  | When it was set |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `kind` | `escalate_after` | Escalate the run if it is still open | database |
|  | `clarification_sla` | Escalate if the questions are unanswered |  |
|  | `review_due` | Open the next review run of a continuous terminal |  |

## Events and health

Events waiting to be delivered, their delivery record, and the worker's heartbeat.

### outbox_event

Events to deliver. An outcome and its event are saved together, so neither can exist alone.

- **Written by:** Orchestrator, API and monitors
- **Rules:** The content never changes; only the delivery columns do. Events of one use case are delivered in order. Never deleted.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `event_id` | `uuid` | Yes | PK | Event ID, ordered by time |
| `event_type` | `text` | Yes |  | What happened, e.g. `T2.pass` |
| `usecase_id` | `text` | No | FK → `usecase` | Use case |
| `correlation_id` | `text` | Yes |  | Groups all events of a use case, e.g. `UC-0001/lifecycle` |
| `causation_run_id` | `text` | No | link → `terminal_run` | Run that caused the event |
| `payload` | `jsonb` | Yes |  | Facts the receiver needs; the keys depend on the kind of event, see [Event payloads](#event-payloads) |
| `created_at` | `timestamptz` | Yes |  | When it was written |
| `attempts` | `integer` | Yes |  | Failed delivery attempts. Default `0` |
| `next_attempt_at` | `timestamptz` | Yes |  | When to try next |
| `processed_at` | `timestamptz` | No |  | When it was delivered |
| `dead_lettered_at` | `timestamptz` | No |  | When delivery was given up, after the fifth failure |
| `last_error` | `text` | No |  | Last delivery error |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `event_type` | *list* | [Event types](#event-types) | specs |

### processed_event

Events already delivered, so none is handled twice.

- **Written by:** Orchestrator
- **Rules:** One row per event.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `event_id` | `uuid` | Yes | PK, FK → `outbox_event` | Event |
| `processed_at` | `timestamptz` | Yes |  | When it was delivered |

### dead_letter_action

What people did about events that could not be delivered.

- **Written by:** Platform, by the dead-letter role
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `dead_letter_action_id` | `integer` | Yes | PK | Row number |
| `event_id` | `uuid` | Yes | FK → `outbox_event` | Event |
| `action` | `text` | Yes |  | What was done |
| `actor` | `text` | Yes |  | Account name |
| `at` | `timestamptz` | Yes |  | When |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `action` | `requeue` | Try to deliver it again | database |

### orchestrator_heartbeat

Last sign of life of each worker. Read by the health check.

- **Written by:** Orchestrator
- **Rules:** One row per worker, overwritten.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `worker_id` | `text` | Yes | PK | Worker's host name by default |
| `beat_at` | `timestamptz` | Yes |  | Last heartbeat |

## Policy, agents and tools

Every rule checked, agent attempt, model call, document read and tool call.

### run_parameter_set

The guardrail limits a run uses, frozen the first time they are needed.

- **Written by:** Policy engine
- **Rules:** Append-only. One row per run.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `run_id` | `text` | Yes | PK, FK → `terminal_run` | Run |
| `risk_tier` | `text` | Yes |  | Tier the limits were taken from |
| `guardrail_version` | `text` | Yes |  | Version of the guardrail catalogue |
| `parameters` | `jsonb` | Yes |  | Each limit with its value and source |
| `rejected` | `jsonb` | Yes |  | Use case values refused because they were looser than the guardrail |
| `resolved_at` | `timestamptz` | Yes |  | When they were frozen |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `risk_tier` | `low` | Internal users, no PII, read-only tools, autonomy <= L2 | database |
|  | `medium` | Customer-facing or PII, limited write actions |  |
|  | `high` | Regulated data (PHI, financial), autonomous write actions, autonomy >= L3 |  |

### policy_decision

Every rule check and every permission check.

- **Written by:** Policy engine
- **Rules:** Append-only. Kept even when the action itself fails.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `policy_decision_id` | `integer` | Yes | PK | Row number |
| `kind` | `text` | Yes |  | Which kind of check |
| `run_id` | `text` | No | link → `terminal_run` | Run, when there is one |
| `usecase_id` | `text` | No | link → `usecase` | Use case |
| `terminal_id` | `text` | No |  | Terminal |
| `check_id` | `text` | Yes |  | What was checked: `PRE-…`, `CTL-…`, `MON-…`, `plus:<role>`, `external:<body>`, `then_when:<event>` or `authorize` |
| `rule` | `text` | Yes |  | The rule, or the permission asked for |
| `actor` | `text` | No |  | Who asked; permission checks only |
| `passed` | `boolean` | Yes |  | Whether it passed |
| `value` | `jsonb` | No |  | Raw result of the rule; empty when it could not be evaluated |
| `reason` | `text` | Yes |  | Why |
| `inputs` | `jsonb` | Yes |  | The evidence the rule read |
| `synthetic` | `boolean` | Yes |  | Whether any of that evidence was synthetic |
| `fail_safe` | `boolean` | Yes |  | Whether the safe default was used because the rule could not be evaluated |
| `duration_ms` | `numeric` | Yes |  | Time taken, in milliseconds |
| `decided_at` | `timestamptz` | Yes |  | When |
| `attempt` | `integer` | No |  | Build attempt; control checks only |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `kind` | `evaluate` | A rule: prerequisite, control, monitor or condition | database |
|  | `authorize` | A permission: may this agent do this? |  |
| `passed` | `true` | Passed, or allowed | code |
|  | `false` | Failed, refused, or could not be evaluated |  |
| `synthetic` | `true` | Used sample evidence; a monitor never raises an event on it | code |
|  | `false` | Used real evidence only |  |
| `fail_safe` | `true` | Could not be evaluated, so the safe choice was made: approval required, or no follow-on event | code |
|  | `false` | Evaluated normally |  |

### agent_attempt

One build or review attempt by an agent, with totals.

- **Written by:** Agent runner and reviewer
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `agent_attempt_id` | `integer` | Yes | PK | Row number |
| `run_id` | `text` | Yes | FK → `terminal_run` | Run |
| `kind` | `text` | Yes |  | Build or review |
| `attempt` | `integer` | Yes |  | Attempt number within the run |
| `agent_id` | `text` | Yes |  | Agent, e.g. `t3-builder-agent` |
| `agent_version` | `text` | Yes |  | Version of the agent |
| `implementation` | `text` | Yes |  | How the agent worked |
| `prompt_hash` | `text` | No |  | Prompt used; empty for a stub |
| `playbook_hashes` | `jsonb` | Yes |  | Playbooks used, with their hashes. Default `{}` |
| `context_hash` | `text` | Yes |  | Hash of the input given to the agent |
| `steps` | `integer` | Yes |  | Model calls made |
| `tokens_in` | `integer` | Yes |  | Tokens sent |
| `tokens_out` | `integer` | Yes |  | Tokens received |
| `cost_usd` | `numeric(14, 6)` | No |  | Cost in US dollars; empty when unknown |
| `corrections` | `integer` | Yes |  | Times the agent was asked to fix its answer |
| `outcome` | `text` | Yes |  | How the attempt ended |
| `limit_reached` | `text` | No |  | Which limit stopped it |
| `reason` | `text` | No |  | Why it failed or stopped |
| `started_at` | `timestamptz` | Yes |  | When it started |
| `ended_at` | `timestamptz` | Yes |  | When it ended |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `kind` | `build` | The terminal's agent produced artifacts | database |
|  | `review` | The reviewer scored them |  |
| `implementation` | `model` | Used an AI model | database |
|  | `stub` | Used fixed sample answers, with no model |  |
| `outcome` | `artifacts` | Build finished | database |
|  | `clarification` | Stopped to ask a person |  |
|  | `recommendation` | Review finished |  |
|  | `budget_exceeded` | Hit a limit; the run escalates |  |
|  | `failed` | No usable answer; a build is retried, a review escalates |  |
|  | `model_unavailable` | No model could answer |  |
| `limit_reached` | `steps` | Too many model calls | database |
|  | `tokens` | Too many tokens |  |
|  | `timeout` | Too much time |  |

### model_call

One row per model tried, including models that were skipped.

- **Written by:** Model gateway
- **Rules:** Append-only. The cost views are built from this table.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `model_call_id` | `integer` | Yes | PK | Row number |
| `agent_attempt_ref` | `text` | Yes | link → `agent_attempt` | Attempt it belongs to, `<run_id>/<kind>/<attempt>` |
| `run_id` | `text` | Yes | FK → `terminal_run` | Run |
| `usecase_id` | `text` | Yes | link → `usecase` | Use case |
| `terminal_id` | `text` | Yes |  | Terminal |
| `agent_id` | `text` | Yes |  | Agent |
| `tier` | `text` | Yes |  | Type of model asked for |
| `entry_index` | `integer` | Yes |  | Position of this model in the tier's list, from 1 |
| `provider` | `text` | Yes |  | Company behind the model |
| `model` | `text` | Yes |  | Model name, e.g. `anthropic/claude-opus-5-5` |
| `prompt_hash` | `text` | No |  | Prompt used |
| `context_hash` | `text` | Yes |  | Hash of the input |
| `tokens_in` | `integer` | Yes |  | Tokens sent |
| `tokens_out` | `integer` | Yes |  | Tokens received |
| `usage_estimated` | `boolean` | Yes |  | Whether the token counts are estimates |
| `cost_usd` | `numeric(14, 6)` | No |  | Cost in US dollars; empty when the price is unknown |
| `cost_known` | `boolean` | Yes |  | Whether the cost is known |
| `latency_ms` | `numeric` | Yes |  | Time taken, in milliseconds |
| `outcome` | `text` | Yes |  | How the call ended |
| `reason` | `text` | No |  | Why it failed or was skipped |
| `fallback` | `boolean` | Yes |  | Whether a backup model gave this answer |
| `tried` | `jsonb` | Yes |  | Models tried before this one. Default `[]` |
| `called_at` | `timestamptz` | Yes |  | When |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `tier` | `reasoning` | Strongest reasoning models for analysis and judgement | specs |
|  | `coding` | Models tuned for code generation |  |
|  | `standard` | Cost-efficient models for routine steps |  |
| `provider` | `anthropic` | Anthropic (Claude) | specs |
|  | `openai` | OpenAI (GPT) |  |
|  | `gemini` | Google (Gemini) |  |
| `usage_estimated` | `true` | The provider gave no token counts, so they are estimated | code |
|  | `false` | Counts reported by the provider |  |
| `cost_known` | `true` | Cost could be worked out | code |
|  | `false` | Price not known; left out of cost totals |  |
| `outcome` | `ok` | Usable answer | database |
|  | `outage` | Provider unavailable; the next model is tried |  |
|  | `refusal` | The model declined; no other model is tried |  |
|  | `truncated` | Answer cut off or empty |  |
|  | `request_error` | The request or reply was not valid |  |
|  | `skipped` | Not tried: no key, data too sensitive or input too long |  |
| `reason` | `no_key` | Skipped: no API key | code |
|  | `data_class` | Skipped: not approved for this sensitivity |  |
|  | `context` | Skipped: input too long |  |
|  | `rate_limit` | Outage: too many requests |  |
|  | `timeout` | Outage: no reply in time |  |
|  | `auth` | Outage: key rejected |  |
|  | `server` | Outage: provider error |  |
|  | `connection` | Outage: could not connect |  |
|  | `content_policy` / `content_filter` / `refusal` | Refusal: blocked by the provider or declined by the model |  |
|  | `context_window` | Request error: input too long for the model |  |
|  | `bad_request` / `api_error` | Request error: provider rejected the request |  |
|  | `malformed_reply` | Request error: reply could not be read |  |
|  | `length` / `empty` | Truncated: cut off, or no text. Other provider stop codes can appear |  |
| `fallback` | `true` | A backup model answered | code |
|  | `false` | The first available model was used, or there was no answer |  |

### cost_alert

The first time a use case's model cost reaches an alert level. Alerts never stop a run.

- **Written by:** Model gateway
- **Rules:** Append-only. One row per use case and level.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `cost_alert_id` | `integer` | Yes | PK | Row number |
| `usecase_id` | `text` | Yes | link → `usecase` | Use case |
| `level_usd` | `numeric(14, 2)` | Yes |  | Level reached, in US dollars |
| `total_usd` | `numeric(14, 6)` | Yes |  | Total at that moment |
| `recorded_at` | `timestamptz` | Yes |  | When |

### knowledge_retrieval

Every document section an agent was shown, so citations can be checked.

- **Written by:** Agent runtime
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `knowledge_retrieval_id` | `integer` | Yes | PK | Row number |
| `run_id` | `text` | Yes | FK → `terminal_run` | Run |
| `attempt` | `integer` | Yes |  | Build attempt |
| `step` | `integer` | Yes |  | Step within the attempt |
| `source` | `text` | Yes |  | Knowledge source |
| `operation` | `text` | Yes |  | How it was found |
| `request` | `text` | Yes |  | Search text or document asked for |
| `document` | `text` | Yes |  | Document |
| `section` | `text` | Yes |  | Section; empty for the text before the first sub-heading. Default empty text |
| `content_hash` | `text` | Yes |  | Hash of the text shown |
| `data_class` | `text` | Yes |  | Sensitivity of the document |
| `synthetic` | `boolean` | Yes |  | Whether the document is made-up sample data |
| `retrieved_at` | `timestamptz` | Yes |  | When |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `source` | *list* | [Knowledge sources](#mcp-servers-and-scopes), the servers hosted by `knowledge` | specs |
| `operation` | `search` | Found by a search | database |
|  | `read` | Document opened directly |  |
| `data_class` | `public` | Public information. Least sensitive | specs |
|  | `internal` | Internal, non-personal information |  |
|  | `synthetic_or_masked` | Synthetic data or masked copies of real data |  |
|  | `confidential_masked` | Confidential data with masking applied |  |
|  | `confidential` | Confidential data |  |
|  | `restricted` | Regulated data such as PHI or financial records. Most sensitive |  |
| `synthetic` | `true` | Sample document | code |
|  | `false` | Real document |  |

### tool_call

Every call by an agent to an acting tool on an MCP server (tools server and pilot bridge), including refused ones. Knowledge tools (search and read) are not recorded here; their results go to [`knowledge_retrieval`](#knowledge_retrieval).

- **Written by:** Platform, not the agent
- **Rules:** Append-only. Any outcome except `ok` needs a reason.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `tool_call_id` | `integer` | Yes | PK | Row number |
| `run_id` | `text` | Yes | link → `terminal_run` | Run |
| `usecase_id` | `text` | Yes | link → `usecase` | Use case |
| `terminal_id` | `text` | Yes |  | Terminal |
| `attempt` | `integer` | Yes |  | Build attempt |
| `step` | `integer` | Yes |  | Step within the attempt |
| `tool` | `text` | Yes |  | Tool, named `<server>_<tool>`, e.g. `ci_run` |
| `server` | `text` | Yes |  | MCP server that offers it |
| `scope` | `text` | Yes |  | Permission used on that server |
| `arguments_sha256` | `text` | Yes |  | Hash of the arguments; the arguments themselves are not stored |
| `outcome` | `text` | Yes |  | How the call ended |
| `reason` | `text` | Yes |  | Why it did not succeed. Default empty text |
| `duration_ms` | `integer` | Yes |  | Time taken, in milliseconds |
| `at` | `timestamptz` | Yes |  | When |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `server` | *list* | [MCP servers and scopes](#mcp-servers-and-scopes) | specs |
| `scope` | *list* | [MCP servers and scopes](#mcp-servers-and-scopes) | specs |
| `outcome` | `ok` | Worked | database |
|  | `refused` | Not permitted, or refused by the server |  |
|  | `failed` | Tried, but failed; includes invalid arguments |  |
|  | `timed_out` | Took too long |  |
|  | `unavailable` | The server could not be reached |  |

### tool_result

Results of tool calls that count as evidence, such as a CI run.

- **Written by:** Platform, not the agent
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `tool_result_id` | `integer` | Yes | PK | Row number, quoted as `RES-<n>` |
| `tool_call_id` | `bigint` | Yes | FK → `tool_call` | Call that gave the result |
| `run_id` | `text` | Yes | link → `terminal_run` | Run |
| `usecase_id` | `text` | Yes | link → `usecase` | Use case |
| `terminal_id` | `text` | Yes |  | Terminal |
| `kind` | `text` | Yes |  | Kind of evidence |
| `package_hash` | `text` | No |  | Package the result is about |
| `result` | `jsonb` | Yes |  | The full result |
| `result_sha256` | `text` | Yes |  | Hash of the result |
| `at` | `timestamptz` | Yes |  | When |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `kind` | `ci` | Build and checks of the agent's code | database |
|  | `harness` | Evaluation against a dataset |  |
|  | `redteam` | Attack tests |  |
|  | `dlp` | Scan for leaked personal data |  |
|  | `deploy` | Deployment to simulated production |  |
|  | `traffic` | Traffic split change or rollback |  |
|  | `kill_switch` | Emergency stop |  |
|  | `environment` | Test environment created or removed |  |
|  | `observability` | Live metrics read |  |
|  | `monitoring` | Monitor configured |  |

### enterprise_record

Records in the mock enterprise systems (ITSM, CMDB and so on).

- **Written by:** Enterprise mock servers; change decisions from the inbox
- **Rules:** Append-only. A change is a new version; the highest version is current.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `enterprise_record_id` | `integer` | Yes | PK | Row number |
| `system` | `text` | Yes |  | Which system |
| `kind` | `text` | Yes |  | Kind of record |
| `record_id` | `text` | Yes |  | Number in that system, e.g. `CHG-1` |
| `version` | `integer` | Yes |  | Version of the record, from 1 |
| `usecase_id` | `text` | Yes | link → `usecase` | Use case |
| `run_id` | `text` | Yes | link → `terminal_run` | Run that created it |
| `terminal_id` | `text` | Yes |  | Terminal that created it |
| `body` | `jsonb` | Yes |  | The record itself |
| `at` | `timestamptz` | Yes |  | When this version was written |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `system` | `servicenow` | IT service management: changes and incidents | database |
|  | `cmdb` | Configuration management database |  |
|  | `agent_registry` | Register of deployed agents |  |
|  | `iam` | Identities and access |  |
|  | `grc` | Governance, risk and compliance |  |
|  | `eval_store` | Evaluation notes |  |
| `kind` | `change` | Change request (`CHG`). Its body holds a state: `new`, `approved` or `rejected` | database |
|  | `incident` | Incident (`INC`), severity 1 (highest) to 4 |  |
|  | `ci` | Configuration item (`CI`) |  |
|  | `agent` | Registered agent (`AG`) |  |
|  | `revocation` | Access removed (`REV`) |  |
|  | `report` | Assurance report (`GRC`) |  |
|  | `note` | Evaluation note (`NOTE`) |  |

## Evidence and ledger

Artifact versions, their content, and the tamper-evident record of each closed run.

### artifact_version

Every version of every artifact. A human edit is a new version, so the agent's original is kept.

- **Written by:** Platform
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `run_id` | `text` | Yes | PK (part), FK → `terminal_run`, link → `artifact_version` | Run |
| `artifact_id` | `text` | Yes | PK (part), link → `artifact_version` | Artifact, as named in the spec, e.g. `build_manifest` |
| `version` | `integer` | Yes | PK (part) | Version number, from 1 |
| `content_hash` | `text` | Yes | FK → `content_blob` | Content, stored in `content_blob` |
| `producer_type` | `text` | Yes |  | Who made this version |
| `producer_id` | `text` | Yes |  | `agent:<run_id>` or an account name |
| `attempt` | `integer` | No |  | Build attempt; empty for people |
| `derived_from_version` | `integer` | No | link → `artifact_version` | Version it was changed from |
| `schema_valid` | `boolean` | Yes |  | Whether it has the columns the spec asks for |
| `created_at` | `timestamptz` | Yes |  | When |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `producer_type` | `agent` | Made by the agent | database |
|  | `person` | Made or edited by a person |  |
| `schema_valid` | `true` | Has the expected columns | code |
|  | `false` | Does not match the expected columns |  |

### content_blob

Artifact content, stored once per distinct content.

- **Written by:** Platform
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `content_hash` | `text` | Yes | PK | Hash of the content |
| `body` | `jsonb` | Yes |  | The content |
| `size` | `integer` | Yes |  | Size in bytes |
| `stored_at` | `timestamptz` | Yes |  | When |

### artifact_attachment

Files attached to an artifact version.

- **Written by:** Platform
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `run_id` | `text` | Yes | PK (part), FK → `artifact_version` | Run |
| `artifact_id` | `text` | Yes | PK (part), FK → `artifact_version` | Artifact |
| `version` | `integer` | Yes | PK (part), FK → `artifact_version` | Artifact version |
| `content_hash` | `text` | Yes | PK (part), FK → `file_object` | File, listed in `file_object` |
| `file_name` | `text` | Yes |  | File name, with no folder |
| `media_type` | `text` | Yes |  | File type |
| `size` | `bigint` | Yes |  | Size in bytes |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `media_type` | *list* | [File types](#file-types) | settings |

### file_object

Uploaded files. The bytes are in the folder `ADLC_FILE_STORE_DIR`.

- **Written by:** Platform
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `content_hash` | `text` | Yes | PK | Hash of the file |
| `size` | `bigint` | Yes |  | Size in bytes |
| `media_type` | `text` | Yes |  | File type |
| `stored_at` | `timestamptz` | Yes |  | When |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `media_type` | *list* | [File types](#file-types) | settings |

### artifact_citation

The source behind a statement in an artifact.

- **Written by:** Platform, from the agent's answer
- **Rules:** Append-only. Must point to something the agent was really shown.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `artifact_citation_id` | `integer` | Yes | PK | Row number |
| `run_id` | `text` | Yes | FK → `artifact_version` | Run |
| `artifact_id` | `text` | Yes | FK → `artifact_version` | Artifact |
| `version` | `integer` | Yes | FK → `artifact_version` | Artifact version |
| `row_index` | `integer` | No |  | Row of the artifact table, from 0; empty for the whole artifact |
| `source` | `text` | Yes |  | Knowledge source |
| `document` | `text` | Yes |  | Document |
| `section` | `text` | Yes |  | Section. Default empty text |
| `content_hash` | `text` | Yes |  | Hash of the text cited |
| `knowledge_retrieval_id` | `bigint` | Yes | FK → `knowledge_retrieval` | Where the agent was shown it |
| `cited_at` | `timestamptz` | Yes |  | When |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `source` | *list* | [Knowledge sources](#mcp-servers-and-scopes), the servers hosted by `knowledge` | specs |

### checklist_result

The reviewer's score for each checklist item.

- **Written by:** Platform, from the reviewer's answer
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `checklist_result_id` | `integer` | Yes | PK | Row number |
| `run_id` | `text` | Yes | FK → `terminal_run` | Run |
| `attempt` | `integer` | Yes |  | Build attempt reviewed |
| `item_id` | `text` | Yes |  | Checklist item, e.g. `CHK-T3-01`, or `general` for findings not tied to one |
| `score` | `integer` | No |  | Score from 0 to 3; empty for `general` |
| `finding` | `text` | No |  | What the reviewer found |
| `recorded_at` | `timestamptz` | Yes |  | When |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `score` | 0 to 3 | Higher is better. The reviewer must explain any score below 3 | code |

### ledger_record

The permanent record of a closed run. Each one holds the hash of the one before, so tampering shows.

- **Written by:** Orchestrator, when a run closes
- **Rules:** Append-only. One record per run, one chain per use case.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `ledger_record_id` | `integer` | Yes | PK | Row number, which is also the chain order |
| `ledger_key` | `text` | Yes |  | Key from the spec, e.g. `UC-0001/T3/run-2` |
| `content_hash` | `text` | Yes |  | Hash of this record |
| `previous_record_hash` | `text` | No | link → `ledger_record` | Hash of the use case's previous record; empty for the first |
| `written_at` | `timestamptz` | Yes |  | When |
| `run_id` | `text` | No | link → `terminal_run` | Run |
| `usecase_id` | `text` | No | link → `usecase` | Use case |
| `content_json` | `jsonb` | No |  | Everything about the run: spec, trigger, outcome, decisions, controls, artifacts |

### verification_run

Each check of the ledger for tampering.

- **Written by:** `adlc-ledger verify`, or a person in the app
- **Rules:** Append-only.

| Column | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `verification_run_id` | `integer` | Yes | PK | Row number |
| `actor` | `text` | Yes |  | Account name, or `cli:<user>` from the command line |
| `scope` | `text` | Yes |  | What was checked |
| `started_at` | `timestamptz` | Yes |  | When it started |
| `finished_at` | `timestamptz` | Yes |  | When it finished |
| `records_checked` | `integer` | Yes |  | Records checked |
| `breaks` | `jsonb` | Yes |  | Problems found: `content`, `chain`, `artifact`, `attachment` or `binding` |
| `verified` | `boolean` | Yes |  | Whether everything matched |

**Values**

| Column | Value | Significance | Set by |
|---|---|---|---|
| `scope` | `all` | Every use case | code |
|  | *a use case ID* | That use case only |  |
| `verified` | `true` | No problems found | code |
|  | `false` | At least one problem, listed in `breaks` |  |

## Views

Views hold no data of their own. They add up rows from the tables above.

### v_run_step

Each step with its duration. From `run_activity`.

| Column | Meaning |
|---|---|
| `run_id` | Run |
| `step` | Step |
| `actor_type` | Kind of actor |
| `actor_id` | Who |
| `started_at` | Start |
| `ended_at` | End |
| `duration_seconds` | Time taken, in seconds |
| `outcome` | Result |
| `run_activity_id` | Source row |

### v_usecase_terminal_summary

Totals per use case and terminal. From `terminal_run` and `run_transition`.

| Column | Meaning |
|---|---|
| `usecase_id` | Use case |
| `terminal_id` | Terminal |
| `runs` | Number of runs |
| `reworks` | Runs opened as rework or after one |
| `clarification_rounds` | Clarification rounds |
| `escalations` | Runs that escalated |
| `automatic_seconds` | Time in `opened`, `building`, `checking` or `reviewing` |
| `waiting_seconds` | Time in `awaiting_clarification`, `awaiting_sign_off` or `escalated`. Time in `blocked` is in neither total |

### v_run_cost

Model cost per run. From `model_call`.

| Column | Meaning |
|---|---|
| `run_id` | Run |
| `usecase_id` | Use case |
| `terminal_id` | Terminal |
| `calls` | Calls that gave an answer |
| `tokens_in` | Tokens sent |
| `tokens_out` | Tokens received |
| `cost_usd` | Known cost, in US dollars |
| `unknown_cost_calls` | Answers whose cost is not known |
| `fallback_answers` | Answers from a backup model |

### v_terminal_cost

Model cost per use case and terminal. From `model_call`.

| Column | Meaning |
|---|---|
| `usecase_id` | Use case |
| `terminal_id` | Terminal |
| `calls` | Calls that gave an answer |
| `tokens_in` | Tokens sent |
| `tokens_out` | Tokens received |
| `cost_usd` | Known cost, in US dollars |
| `unknown_cost_calls` | Answers whose cost is not known |
| `fallback_answers` | Answers from a backup model |

### v_usecase_cost

Model cost per use case. From `model_call`.

| Column | Meaning |
|---|---|
| `usecase_id` | Use case |
| `calls` | Calls that gave an answer |
| `tokens_in` | Tokens sent |
| `tokens_out` | Tokens received |
| `cost_usd` | Known cost, in US dollars |
| `unknown_cost_calls` | Answers whose cost is not known |
| `fallback_answers` | Answers from a backup model |

## Shared value lists

These lists are long and used by several tables. They come from the registered catalogues in `adlc-specs/shared/`.

### Roles

| Role | Responsibility |
|---|---|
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

### Root causes

Why a run is sent back. A terminal offers only the causes its spec routes; T0, T8 and T9 route none by cause, so they accept any of these.

| Root cause | Meaning | Sends the work to |
|---|---|---|
| `qualification` | The use case was qualified wrongly at T0 | T1 → T0 |
| `requirement` | A requirement or threshold is missing or wrong | T1 → T1, T2 → T1, T4 → T1 |
| `design` | The design contract is wrong or incomplete | T2 → T2, T3 → T2, T4 → T2 |
| `architecture` | An architectural or security design gap | T5 → T2 |
| `implementation` | The build does not meet the design | T3 → T3, T4 → T3 |
| `control_missing` | A required control is not implemented | T5 → T3 |
| `missing_evidence` | Evidence a later terminal needs is missing | T6 → the terminal that owns the evidence |
| `ops_gap` | Operational readiness is incomplete | T6 → T6 |
| `defect` | A defect found after deployment | T7 → T3 |
| `readiness_gap` | Release readiness was incomplete | T7 → T6 |
| `environment` | The target environment is wrong or unhealthy | T7 → T7 |

### Special destinations

| Destination | Meaning |
|---|---|
| `human_completion` | The accountable owner completes the artifacts; then normal sign-off |
| `owning_terminal` | The terminal that owns the missing evidence (resolved from the gap list) |
| `owning_terminal_owner` | The accountable owner of the terminal that granted the waiver |
| `lifecycle_closed` | The lifecycle ends for this use case |
| `continue` | The continuous terminal keeps running into the next review period |
| `itsm` | Incident handled in ITSM |
| `rai_board` | The RAI board decides |
| `release_board` | The business owner and release board decide |
| `incident_bridge` | The SRE incident bridge with the service owner |
| `adlc_coe` | The ADLC CoE decides |

### Event types

Event names follow a pattern. `T<n>` is any terminal.

| Pattern | Raised when |
|---|---|
| `T<n>.pass` | A run closed as passed |
| `T<n>.exception` | A run closed with an approved waiver |
| `T<n>.rework.<root cause>` | A run was sent back. |
| `T<n>.escalate` | A run escalated. It stays open |
| `T<n>.terminate` | A person stopped the use case |
| `T9.reentry.T<n>` | T9 sent a live agent back to that terminal |
| `T8.event.<name>` | A monitor found a problem, or a person confirmed one the agent proposed |
| `T7.rollback` | A severe incident requires a production rollback |

**Operational events** (the `<name>` in `T8.event.<name>`)

| Name | Meaning |
|---|---|
| `safety_breach` | Safety or autonomy boundary breached |
| `incident` | Reliability incident |
| `drift` | Online quality dropped below the T4 baseline |
| `cost_overrun` | Cost per task above budget |
| `kpi_shortfall` | Business KPI below target |
| `upstream_change` | Model or tool deprecation notice |
| `waiver_expiring` | A waiver expires soon |

**Events from outside the lifecycle**

| Event | Meaning |
|---|---|
| `usecase.submitted` | A business owner submitted a use case in the intake form |
| `change.requested` | A change to a live agent was requested |
| `lifecycle.review_due` | The scheduled lifecycle review is due |

**Events that open a terminal** (from `spec_trigger`)

| Terminal | Opened by |
|---|---|
| T0 | `T1.rework.qualification`, `T9.reentry.T0`, `usecase.submitted` |
| T1 | `T0.exception`, `T0.pass`, `T2.rework.requirement`, `T4.rework.requirement`, `T9.reentry.T1` |
| T2 | `T1.exception`, `T1.pass`, `T3.rework.design`, `T4.rework.design`, `T5.rework.architecture`, `T9.reentry.T2` |
| T3 | `T2.exception`, `T2.pass`, `T4.rework.implementation`, `T5.rework.control_missing`, `T7.rework.defect`, `T7.rollback`, `T9.reentry.T3` |
| T4 | `T3.exception`, `T3.pass` |
| T5 | `T4.exception`, `T4.pass`, `T8.event.safety_breach` |
| T6 | `T5.exception`, `T5.pass`, `T7.rework.readiness_gap` |
| T7 | `T6.exception`, `T6.pass` |
| T8 | `T7.pass` |
| T9 | `T7.terminate`, `T8.event.cost_overrun`, `T8.event.drift`, `T8.event.kpi_shortfall`, `T8.event.upstream_change`, `T8.terminate`, `change.requested`, `lifecycle.review_due` |

### Event payloads

What `outbox_event.payload` holds. The keys are fixed within each kind of event, not across kinds. Nothing checks them: each place that raises an event writes its own keys. See [Gaps](#gaps).

| Kind | Event types | Keys |
|---|---|---|
| A run closed | `T<n>.pass`, `.exception`, `.rework.<cause>`, `.terminate`, `T9.reentry.T<n>` | All 12 keys every time, null or empty where they do not apply (see below) |
| A run escalated | `T<n>.escalate` | `run_id`, `trigger`, `destination`, `notify` |
| A use case was submitted | `usecase.submitted` | `usecase_id`, `submitted_by` |
| Operational event from a monitor | `T8.event.<name>` | `monitor_id`, `signal`, `threshold`, `measured`, `source_run_id`, `raised_by` |
| Operational event a person confirmed | `T8.event.<name>` | `proposed_by` (the run that proposed it), `proposed_event_id`, `confirmed_by`, `raised_by` |
| Follow-on event | The `then_destination` of an event route | `cause_event_id`, `cause_event` |

**Keys when a run closes**

| Key | Holds |
|---|---|
| `ledger_key` | The run's ledger record |
| `run_id` | The run that closed |
| `status` | `pass`, `exception`, `rework` or `terminate` |
| `root_cause` | For rework only |
| `comment` | Comment of the person whose decision closed the run; every approver's comment is in `sign_off` |
| `decision_fields` | Values the deciding person filled in |
| `target_terminal` | Where rework goes when the terminal reworks itself, or when people chose the terminal; otherwise null |
| `reentry_terminal` | For T9 re-entry: the terminal read from its change impact assessment |
| `waiver_id` | For an exception |
| `emits` | Values passed on, on pass only. An artifact is given as its id, version and content hash |
| `notify` | Roles to inform, from the outcome route |
| `notify_bodies` | Boards or outside bodies notified, on pass only |

**How the payload is used when the event is delivered**

- `target_terminal` opens a terminal that does not subscribe to the event.
- `comment`, `root_cause`, `decision_fields`, `ledger_key`, `status`, `emits` and `reentry_terminal`, when not null, are copied into the new run's `terminal_run.trigger_context`.
- An operational event's whole payload goes into `trigger_context` as `operational_event`. Event-route conditions read it as `trigger.<key>`.

### MCP servers and scopes

`knowledge` servers are the knowledge sources. `tools` servers are the enterprise mocks, and `bridge` servers reach the pilot agent.

| Server | Hosted by | Scopes | What it offers |
|---|---|---|---|
| `sharepoint` | knowledge | `read` | Enterprise documents (policies, strategy) |
| `confluence` | knowledge | `read`, `write` | Enterprise wiki (capabilities, standards, runbooks) |
| `portfolio` | knowledge | `read` | Use-case and agent portfolio (duplicate check) |
| `jira` | knowledge | `read` | Epics and backlog |
| `arch_repo` | knowledge | `read` | Reference architectures and ADRs |
| `mcp_registry` | knowledge | `read` | Approved MCP servers and tools |
| `git` | bridge | `branch_write`, `read` | Source control for the pilot agent |
| `ci` | bridge | `run` | CI pipeline runs and results |
| `prompt_registry` | bridge | `write`, `read` | Versioned prompts and instructions |
| `artifact_store` | bridge | `write`, `read` | Content-addressed build artifacts |
| `harness` | bridge | `run` | Evaluation harness |
| `eval_store` | tools | `write`, `read` | Evaluation runs and results |
| `dataset_registry` | bridge | `read` | Approved datasets |
| `redteam_harness` | bridge | `run` | Red-team test harness |
| `iam` | tools | `read`, `revoke` | Identities and permissions |
| `dlp_scanner` | bridge | `run` | Data loss prevention scanning |
| `control_library` | tools | `read` | Security and RAI control library |
| `grc` | tools | `write`, `read` | Governance, risk and compliance records |
| `servicenow` | tools | `change_create`, `incident_create`, `read` | ITSM change and incident records (mocked in the MVP) |
| `cmdb` | tools | `read`, `write` | Configuration management database (mocked in the MVP) |
| `monitoring` | bridge | `configure`, `read` | Dashboards and alerts |
| `cd` | bridge | `deploy`, `read` | Deployment pipeline (simulated in the MVP) |
| `traffic_manager` | bridge | `write` | Traffic splitting between versions |
| `agent_registry` | tools | `write`, `read` | Enterprise agent registry |
| `observability` | bridge | `read` | Traces, metrics and logs of the pilot agent |
| `feedback` | bridge | `read` | User ratings and complaints |
| `kill_switch` | bridge | `invoke` | Emergency stop for the pilot agent |
| `pilot_env` | bridge | `dev`, `test`, `read` | Pilot dev and test environments from the golden template's infrastructure definitions |

### File types

Set by `ADLC_ATTACHMENT_TYPES`. These are the types in `.env.example`:

| Type | File |
|---|---|
| `application/vnd.openxmlformats-officedocument.wordprocessingml.document` | Word |
| `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` | Excel |
| `application/pdf` | PDF |
| `image/png` | PNG image |
| `image/svg+xml` | SVG image |
| `text/plain` | Plain text |
| `text/markdown` | Markdown |

## Links the database does not enforce

The code keeps these correct, but the database would accept a row that breaks them.

| From | Column | To | Column |
|---|---|---|---|
| `usecase_spec_pin` | `usecase_id` | `usecase` | `usecase_id` |
| `terminal_run` | `terminal_id, spec_version` | `spec_registry` | `terminal_id, version` |
| `terminal_run` | `trigger_event_id` | `outbox_event` | `event_id` |
| `terminal_run` | `pending_waiver_id` | `waiver` | `waiver_id` |
| `terminal_run` | `approvals_after_sign_off_id` | `sign_off` | `sign_off_id` |
| `terminal_run` | `usecase_id, profile_version` | `profile_version` | `usecase_id, version` |
| `outbox_event` | `causation_run_id` | `terminal_run` | `run_id` |
| `policy_decision` | `run_id` | `terminal_run` | `run_id` |
| `policy_decision` | `usecase_id` | `usecase` | `usecase_id` |
| `model_call` | `agent_attempt_ref` | `agent_attempt` | `run_id, kind, attempt` |
| `model_call` | `usecase_id` | `usecase` | `usecase_id` |
| `cost_alert` | `usecase_id` | `usecase` | `usecase_id` |
| `tool_call` | `run_id` | `terminal_run` | `run_id` |
| `tool_call` | `usecase_id` | `usecase` | `usecase_id` |
| `tool_result` | `run_id` | `terminal_run` | `run_id` |
| `tool_result` | `usecase_id` | `usecase` | `usecase_id` |
| `enterprise_record` | `run_id` | `terminal_run` | `run_id` |
| `enterprise_record` | `usecase_id` | `usecase` | `usecase_id` |
| `ledger_record` | `run_id` | `terminal_run` | `run_id` |
| `ledger_record` | `usecase_id` | `usecase` | `usecase_id` |
| `ledger_record` | `previous_record_hash` | `ledger_record` | `content_hash` |
| `artifact_version` | `run_id, artifact_id, derived_from_version` | `artifact_version` | `run_id, artifact_id, version` |

## Defined but not used today

| Where | What | Today |
|---|---|---|
| `waiver.status` | `expired` | Never written. Rules compare the `expiry` date instead |
| `terminal_run.final_status` | `escalate` | Never written. An escalated run stays open until a person acts |
| `spec_outcome_route.destination_kind` | `event` | Allowed, but no registered spec uses it |
| `spec_registry.status`, `spec_catalogue.status` | `retired` | Allowed, but no command sets it |
| `run_transition.actor_type`, `run_activity.actor_type` | `system` | Never written. The orchestrator records the platform's own steps |
| `spec_timeline` | `reminder_after`, `escalate_at_window_end`, `retirement_duration` | Stored, but nothing acts on them. T7 has no `escalate_after`, so a T7 run never escalates for being open too long |

## Gaps

| Where | Gap | Effect |
|---|---|---|
| `outbox_event.payload` | No schema per kind of event, and no common set of keys. The same event type can carry different keys: `T8.event.drift` from a monitor has `measured`, one a person confirmed does not | An event-route condition written for one shape fails on the other. Agents and reports must know each shape |
| `cost_alert` | Rows are written when a use case's model spend reaches a level, but nothing reads them: no screen, endpoint or notification | People learn about high spend only by querying the database |
| Telemetry for T8 (`telemetry` evidence) | Only 4 of the 10 readings the T8 spec needs are measured: `online_eval_score`, `pii_leak_count`, `availability_pct`, `cost_per_task_usd` (plus `monitors`). `policy_violation_rate`, `autonomy_breach_count`, `kpi_values`, `upstream_deprecation_notice` and `safety_breach_severity` are never filled in, and their absence is silent | MON-01, MON-06, MON-07 and MON-08 can never fire. The critical-breach kill switch and T8 escalation never trigger on their own |
| Telemetry for T8 (`telemetry` evidence) | Readings are for the whole pilot: all traffic and all deployed packages added together. The use case asked about is ignored; the per-package breakdown is returned but not used | With more than one live agent, each use case's monitors and controls see every agent's traffic |
| T8 review artifacts | `cost_report` and `kpi_scorecard` are written by the agent with no check against recorded readings, unlike `operating_health_report` (CTL-T8-05) and `drift_report` (CTL-T8-06) | Wrong cost or KPI figures can pass sign-off |
| `agent_attempt`, `model_call` | Captured per `agent_id`, but the cost views add up only by run, terminal and use case, and no screen reports by agent | No view of one lifecycle agent's cost, failure rate or corrections across use cases |
| T9 retirement (`terminal_run.mode` = `retire`) | **Terminate** at T9 needs only the business owner and is allowed at any time, even while the retirement controls (CTL-T9-04 to 06) fail. Plain **pass** routes to the re-entry terminal; people must choose pass with `lifecycle_closed` to close properly | Retirement can be marked done without revoking access, disposing of data or the 3 approvals |
| T9 retirement (`terminal_run.mode` = `evolve`) | `mode` is fixed when the run opens. A T9 run opened by drift, cost, a change request or a lifecycle review stays in `evolve`. Terminating it ends the use case with no retirement run | The agent can stay live, with its access in place, after the use case is terminated |
| `spec_timeline.retirement_duration` | Retirement has a per-tier limit (5d, 10d, 20d), but nothing acts on it; only the general `escalate_after` (7d) applies | A slow retirement is not escalated by its own limit |
| T9 retirement | Retirement covers the whole use case; there is no per-agent scope | One agent of several cannot be retired alone (see [agent-level-metrics.md](agent-level-metrics.md); proposed design in [agent-driven-work-lifecycle.md](agent-driven-work-lifecycle.md#retiring-one-agent-the-use-case-continues)) |
| T9 artifacts in `retire` mode | `change_impact_assessment`, `revalidation_plan` and the other change artifacts stay mandatory when retiring | The agent must produce change paperwork that does not apply to a retirement |
| `knowledge_retrieval` | A knowledge search or read leaves a row only when it returns results. An empty search, a refused call, a failed call or an unavailable source is recorded only in the traces. Knowledge tools never write to `tool_call` | The database cannot show how often an agent searched and found nothing, or was refused. A clarification's `looked_in` cannot be fully checked against the record |

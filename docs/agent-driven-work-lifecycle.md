# Agent-proposed, human-decided work across terminals (T0 to T9)

Status: **design note, not built** (2026-12-23). It extends the T0 to T3 note
([`terminal-units-of-work.md`](terminal-units-of-work.md), now replaced by this one) to the whole lifecycle. Nothing
here changes code or specs yet; building it needs Spec Kit features (last section). Sources: `adlc-specs/terminals/`
T0 to T9, `adlc-specs/shared/roles.yaml`, `src/adlc/orchestration/router.py`, `routing.py`, `states.py`,
`src/adlc/policy/evidence.py`. Related: [`agent-level-metrics.md`](agent-level-metrics.md),
[`data-dictionary.md`](data-dictionary.md).

## 1. Principle

**Agent judgement within deterministic boundaries: agents propose, people decide, the spec sets the boundaries.**

- After doing its work, a terminal agent proposes **what work can start next, in which terminal, at what level**,
  from the evidence it has. It shows options with their trade-offs.
- The people the spec names for that work choose an option, edit it or reject it.
- The platform enforces only the **minimum prerequisites** the spec sets for that work, and a few **safety
  reflexes**. Everything else is the agent's judgement, guided by playbooks (checklists, not controls).
- **Parallel or sequential is not chosen up front.** It follows from which work items are ready and what people
  agree to.

This replaces start by subscription (`trigger.on` forward events) and the rule that only one main-chain terminal is
open per use case. Research framing: framed autonomy (Calvanese et al., Agentic BPM manifesto, 2026) and
consultation or merge-readiness packs (Hassan et al., Agentic Software Engineering, 2025); see section 15.

### Agent judgement within deterministic boundaries

The agent's judgement is free only inside boundaries the platform enforces deterministically from the spec.
The boundaries never depend on a model's output. Three layers work together:

| Layer | Decides | Examples |
|---|---|---|
| **Deterministic boundaries (spec)** | What is allowed and what must happen | Eligibility (prerequisites); allowed targets per terminal; rework routing by root cause; re-entry no later than the earliest altered terminal and minimum path by impact; hard constraints (fixed hash, pass order, one deployment per environment, move limit); reflexes; schedules; **the baseline option, mandatory starts and nudges** (below); who agrees and signs off |
| **Agent judgement (contextual evidence)** | What to propose within the boundaries | Which eligible items to bundle and at what level; timing; parallel or sequential and soft `depends_on`; options and trade-offs; preparation tasks; root cause, change class, re-entry terminal and path (from the impact), split or merge |
| **People** | What happens | Choose, edit, reject or defer; sign off |

The agent's evidence is the terminal's artifacts, the signals the spec names, the work item plan and its
dependencies, run history (rework, earlier rejections), grounding (catalogue, past use cases) and earlier decisions.

Three rules make sure forward progress never depends on agent judgement alone (added 2026-12-23):

1. **Baseline option (Option 0).** With every proposal, the platform computes the option today's routing would give:
   the spec's `pass` route for every eligible item, in sequence. It is always shown next to the agent's options, and
   the agent must explain where and why its options differ. People always have a safe default, and the measures
   show whether the agent's options do better than the rules.
2. **Mandatory starts.** Follow-ons that must never wait for a proposal are listed in the spec and started by the
   platform, like reflexes: T8 monitoring for the Live Features after a T7 pass; the emergency fast path after an
   accepted emergency change; the retrospective T4 and T5 Tasks after an emergency change. They are recorded in the
   ledger with the rule that started them.
3. **Nudge for idle eligible work.** If an item has been eligible for longer than the spec's time for its tier and
   no one has proposed it, the agent is asked to propose it or explain why not, and the item's owner is notified.
   Eligible work cannot sit idle because no proposal point came up.

## 2. How work starts today

- **By subscription.** Each terminal lists the events it listens for in `trigger.on`; the router opens a run for
  every subscriber (`router.py`, `routing.subscribers`).
- **Prerequisites after opening.** A run whose prerequisites fail sits in `blocked` and re-checks on the next event.
- **Evidence from the latest closed run** of the upstream terminal (`evidence.py`).
- **One scope: the whole use case.** The lifecycle is linear.
- **Already agent-proposed, human-decided:** the outcome of a run (pass, rework with root cause, exception), and in
  T9 the change class and re-entry terminal. This design extends that pattern to what starts next.

## 3. Building blocks

| Block | What it is | Where it lives |
|---|---|---|
| Work item | Epic, Feature, Story, Task, plus Spike, Enabler Story, Bug, Increment, Change Feature, Agent Retirement Feature (section 4) | `work_item`, `work_item_link` |
| Unit of work | One or more work items of one level that a terminal takes on together | `work_unit`, `work_unit_item` |
| Signal | A named fact the agent reads from artifacts, monitors or the registers | Spec, per terminal (`proposal.signals`) |
| Proposal point | When the agent proposes: at sign-off, mid-run when something becomes ready, or on a monitored event | Spec, per terminal |
| Proposal | One or more options; each option lists target terminals, level, items, timing, rationale, evidence, risks | `work_proposal`, `proposal_option` |
| Decision | Choose an option, edit, reject with a reason, defer | `work_decision` |
| Guard | Minimum prerequisites per target terminal and item kind | Spec (`units`), policy engine |
| Reflex | Automatic safety action that does not wait for a person | Spec (existing `immediate` actions) |
| Agree roles | Who decides, per target terminal and item kind | Spec (`agree`) |
| Guidance | How to turn signals into options | Playbooks |
| Baseline option | Option 0: today's routing applied to the eligible items, shown with every proposal | Platform, from `outcome_model` routes |
| Mandatory start | A follow-on the platform starts without a proposal | Spec (`mandatory_starts`) |
| Nudge | A prompt to propose when an item has been eligible too long | Spec (`proposal.nudge_after`, per tier) |

## 4. Work items and levels

| Item | Created in | Purpose |
|---|---|---|
| Epic | T0 | The use case |
| Spike | T0 to T3 (rare after) | Resolve an uncertainty; linked to the artifact gap it closes |
| Preparation Task | Any terminal, for a role | Long-lead work started early: data access, landing zone, DPIA preparation, CAB slot |
| Feature | T1 (seeded by T0) | A slice of value; requirements, design and build can move per Feature |
| Story | T1; enabler Stories in T2 | A requirement or enabler. A Story's Feature is optional |
| Task | T3 onwards | A concrete piece of build, verification, assurance or release work |
| Bug | T3 onwards | A defect; linked to the Story and to the root-cause terminal |
| **Increment** | T3 | **A bundle of built items with one candidate package (hash).** T4 to T7 verify, assure, release and deploy increments |
| Live Feature | T7 | The Feature's state once deployed; T8 watches it |
| Change Feature | T9 | One accepted change, with its change class and re-entry terminal |
| Agent | T2 (declared in an agent inventory), registered in T7 | One agent built in the use case, with its harness; the unit that evolves or retires |
| Agent Retirement Feature | T9 | Retires one agent and its harness; tasks from `retirement_procedure` scoped to that agent |
| Use case retirement | T9 | Every agent retired, then the Epic closes |

**Levels shift along the lifecycle:**

| Terminals | Units hold | Why |
|---|---|---|
| T0 | The Epic, Spikes, Preparation Tasks | Qualification is about the whole use case |
| T1 to T3 | Features, Stories (Tasks in T3) | Scope can be sliced; each slice moves on its own |
| T4 to T7 | Increments (with Tasks and Bugs inside) | They verify and release a fixed package; the package is the unit, not a Story |
| T8 | The live service (Live Features) | Operation is continuous; work items come from monitoring |
| T9 | Change Features and Agent Retirement Features, each naming its agents; use case retirement | Each change is its own unit and re-enters where agreed; agents evolve or retire one at a time |

Rules for a unit (from the T0 to T3 note, unchanged):

- One level per unit; an item is in at most one active unit per terminal; a Story-level unit needs no Feature.
- Prerequisites are checked per item; a unit is eligible only when every item is.
- A unit is created when the agent proposes it.
- Sign-off is per unit; pass order holds per item.
- Rework is per item.
- **A proposal option can hold several units.** One level applies to each unit, not to the proposal, so people still
  decide once: "T2: unit A = Features F1, F2; unit B = Stories S6, S9" is one option on one card.

### Preparation Tasks

A Preparation Task is long-lead work that a later terminal will need, started early and **owned by a role, with no
terminal run** until the terminal that needs it starts.

- The spec lists the kinds a terminal may propose, each with its owner role and the terminal and prerequisite it
  feeds, so the agent cannot invent owners.
- A person in the owner role picks it up from their inbox. Status: proposed, agreed, in progress, done, cancelled.
- When done, it carries evidence (for example an access grant record).
- When the terminal it feeds starts, the Task is linked to that unit. If the Task is not done when a prerequisite
  needs it, the item waits and the board shows "waiting on PT-n (role)".
- Overdue Tasks notify and escalate by the terminal's timeline settings.

**Example (TriageBot, T0).** While building `data_access`, the T0 agent finds that the ServiceNow incident history
needs a data owner's approval, usually three weeks. It makes an early proposal:

| Field | Value |
|---|---|
| Task | PT-1: read access to masked ServiceNow incident history |
| Owner role | `data_owner` |
| Feeds | T2 `data_strategy`; T4 golden dataset (PRE-T4-05) |
| Needed by | Before the first T2 Feature design unit |
| Evidence when done | The access grant record |
| Why now | Lead time of about three weeks; T1 and T2 take longer, so starting now removes a wait |

The product owner agrees. The data owner works on it while T0 finishes and T1 runs. By the time T2 starts, PT-1 is
done and linked to the T2 baseline unit. If it were late, only the items that need the data would wait.

A second Task in the same proposal could be PT-2: the landing zone request to `sre`, because the risk tier is high and
the landing zone review is long.

## 5. The cycle at every terminal

```
work done in a terminal
  → agent reads signals            (spec: proposal.signals)
  → platform lists eligible items  (spec: units.prerequisites)
  → agent proposes options         (only eligible items; evidence cited)
  → people decide                  (spec: units.agree)
  → platform re-checks and starts  (run per unit, input snapshot)
  → outcomes measured              (accepted? rework later? time saved?)
```

**Proposal points:**

| Point | When | Used for |
|---|---|---|
| Closing | Part of the sign-off pack | The main next-work proposal; decided with the sign-off, so no second round |
| Early | Mid-run, when something becomes ready | Preparation Tasks, items ready before the rest |
| Event | On a monitored event (T8) or a scheduled review | Investigation, change candidates, reviews |

**Every proposal also shows Option 0,** the rule-based baseline, and the agent's reasons for differing from it.

**The decision:** choose an option (Option 0 included), edit it (add or remove items, change timing), reject with a reason (goes back to
the agent, which may propose again) or defer (re-proposed at the next proposal point).

## 6. T0 Intake & Qualification

**Signals:** suitability verdict, feasibility confidence, risk tier, data readiness, scope breadth (journeys,
personas), novelty (catalogue, past use cases), overlap with an existing use case, open uncertainty (spikes).

**Can propose:** T1 at Epic level (requirement baseline), candidate Features as seeds, Spikes, Preparation Tasks,
terminate or redirect.

| Situation | Main proposal | Alternative shown |
|---|---|---|
| Clear, low risk, known pattern | T1 for the whole Epic; flag the pattern for reuse | none |
| Clear but broad | T1 baseline seeded with candidate Features | T1 whole Epic at once |
| Suitability or feasibility unclear | Spikes first; T1 on the parts not affected | Hold T1 until spikes close |
| High risk or sensitive data | T1 baseline plus Preparation Tasks now (data access, DPIA preparation, landing zone) | T1 only |
| Data blocked | T1 baseline; dependent Features marked "waiting on data" | Hold T1 |
| Partly suitable | T1 for the suitable journeys; others out of scope | Whole scope with a risk note |
| Not suitable | Terminate or redirect | Rework T0 with more evidence |
| Overlaps an existing use case | Extend that use case through its T9 | New Epic, with a reason |

**Decides:** the T0 sign-off roles (business owner; product owner proposed).

## 7. T1 Requirements & Outcome

**Signals:** Feature and Story readiness (acceptance criteria, test scenarios), `depends_on`, autonomy and risk per
Feature, open spikes, NFR stability, KPI and threshold completeness.

**Can propose:** T2 architecture baseline; T2 per Feature or Story bundle; enabler candidates; Spikes rolled over;
Preparation Tasks (golden dataset labelling with the data owner, early T4 eval design); rework to T0.

| Situation | Main proposal | Alternative shown |
|---|---|---|
| All Features ready, independent | T2 baseline, then Features in parallel | Features in sequence by priority |
| One Feature depends on another | Sequence with `depends_on` | Parallel with the shared decision made first |
| One Story blocked by a spike | Move the other Stories now; hold the blocked one | Hold the Feature |
| Standalone Stories | Story-level units | Group them into a Feature |
| Eval thresholds signed | Preparation Task: golden dataset build with the data owner, so T4 is ready | Wait for T4 |
| Qualification gap found | Rework to T0 for the affected items | Exception with waiver |

**Decides:** per item kind in the T2 spec (`agree`), for example the solution architect for design units; T1
sign-off stays product owner and business owner.

## 8. T2 Architecture & Design

**Signals:** design decisions per item, tool contracts, enabler needs, template pin, landing zone readiness, shared
components, security architecture status.

**Can propose:** T3 enabler units; T3 per Feature or Story; Preparation Tasks for T5 (threat model on the
architecture, privacy assessment preparation); rework to T1.

| Situation | Main proposal | Alternative shown |
|---|---|---|
| Enablers needed | Infrastructure first: T3 enabler units before Features | Enablers and Features together |
| Shared design decision | Features using it move together | Sequence them |
| Contract not ready for one Story | Hold only that Story | Hold the Feature |
| Security architecture signed | Preparation Task: T5 threat modelling starts on the design | Wait for T5 |
| Scope gap | Rework to T1 for the affected items | Exception |

**Decides:** per item kind in the T3 spec; T2 sign-off stays solution architect and security officer.

## 9. T3 Build & Integration

**Signals:** Tasks done or blocked, Bugs, test results, design conformance (deviations), which items are built.

**Can propose:** Task bundles within T3; **an Increment** (which built items go into the candidate package) for T4;
rework to T2 or T1 per item.

| Situation | Main proposal | Alternative shown |
|---|---|---|
| Independent Tasks | Parallel Task bundles | One bundle |
| Some Features built, others not | Increment 1 with the built Features to T4 now | Wait and send one increment |
| Built items depend on unbuilt ones | Hold them out of the increment | Include with feature flags off |
| Design gap | Rework to T2 for that Story only | Design deviation approved by the solution architect |

**Decides:** T4 spec `agree` for increments (for example the QA eval lead and the engineering lead).

## 10. T4 to T7: verify, assure, release and deploy an increment

These terminals verify and release a **fixed package**, so no new Features or Stories are created here (as agreed for
work items). Their units are **Increments**; inside a unit the agent proposes Tasks and raises Bugs.

| Terminal | Signals | Can propose | Typical situations |
|---|---|---|---|
| T4 Evaluation | Quality and RAI vs thresholds, defects by severity and root cause, judge calibration, cost and latency | T5 for the increment; rework per Bug to T3, T2 or T1; Preparation Tasks for T6 (runbook, rollout plan) | Thresholds met → T5 now. Minor Bugs only → T5 in parallel with the fix, re-verify by regression. Critical Bug → rework, new candidate, T4 again |
| T5 Trust, Risk & Assurance | Threat model results, control evidence, residual risks, tier | T6 for the increment; rework to T3 or T2; Preparation Tasks for T6 and T7 (CAB slot, change request) | Low tier, no findings → T6 now. Residual risk needs acceptance → T6 with a risk acceptance Task for the risk owner |
| T6 Release Readiness | Gate evidence complete per item, ops readiness, change window | T7 for the increment; gap Tasks for the owning terminal | All evidence in → T7 in the change window. Gap in one item → release the increment without it (re-cut) or rework |
| T7 Deployment & Transition | Stage metrics, smoke results, hypercare | Next rollout stage; T8 for the Live Features; rollback; rework to T3 or T6 | Stage healthy → next stage (full rollout by the service owner, per the spec). Degraded → rollback |

**Constraints that stay hard:**

- The package hash is fixed from T3 to T7 (PRE-T7-03). Any change makes a new candidate and goes back to T4.
- T6 needs every item in the increment passed (or excepted) in T0 to T5 (PRE-T6-01, scoped to the increment).
- **One deployment per environment at a time.** Increments can be in T4, T5 and T6 at once, but T7 takes them one
  after another per environment.
- Existing approvals stay: T5 by tier (including the RAI board for high), CAB when the tier needs it, T7 stage
  approval for full rollout.

### Splitting and merging increments

T3 proposes **one increment per proposal**. Later, the agent in T4, T5 or T6 **may propose to split or merge
increments** (decided 2026-12-23).

| Move | Typical reason | What happens |
|---|---|---|
| Split | A critical Bug in one Feature; the others passed | T3 rebuilds without that Feature: new package, new hash, a new increment for the passing items; the failing Feature stays behind for the fix |
| Merge | Two increments in T4 to T6 at the same time; one change window or CAB slot for both | T3 builds one package from both: new hash, one increment |

**Impact:**

- **A new hash means a new increment.** The hash rule (PRE-T7-03) does not change, so every split or merge goes
  back through T3 (rebuild) and T4.
- **Verification scope is proposed, not assumed.** The T4 agent proposes full evaluation for changed items and
  regression for carried-over ones, with the reason; the QA eval lead decides. Evidence from the old increment is
  not reused for the new hash without that decision.
- **T5 and T6 evidence:** T5 decides by tier whether a delta assessment is enough. A split or merge after T6 sign-off
  invalidates the release authorisation; the new increment goes through T6 again.
- **No split or merge during T7.** Once deployment has started, swapping the package would leave users or
  environments on different code with no verified package behind it. The choice is to carry on with the rollout or
  roll back, then fix through rework and send a new increment to T4.
- **Lineage is recorded.** The new increment has a `supersedes` link to the old ones, and the old ones close as
  superseded, so the board and the ledger show where each item went.
- **Cost:** each move costs at least one T3 build and one T4 cycle. The agent shows that cost next to the time saved
  or the risk removed.

**Move limit (before T7, configurable per risk tier).**

- An **increment line** is an increment plus every increment that replaced it by a split or merge (followed through
  the `supersedes` links). Each split or merge is **one move**.
- The spec sets, per risk tier, how many moves an increment line may have **without extra approval**, and who
  decides any move beyond that.
- A move over the limit is **not refused**. It goes to the roles the spec names for that tier, with the history of
  the earlier moves; they decide whether to move again or to fix the problem upstream (repeated re-cutting usually
  means a scope or quality problem in an earlier terminal).
- The limit applies before T7 only; during T7 no move is possible at all.

Sketch (in the T3 spec, which creates increments; values are examples):

```yaml
increments:
  max_moves:                # splits + merges per increment line, before T7, without extra approval
    low: 3
    medium: 2
    high: 1
  over_limit:               # who decides a further move
    low: {roles: [engineering_lead], min_approvers: 1}
    medium: {roles: [engineering_lead], min_approvers: 1}
    high: {roles: [engineering_lead, risk_owner], min_approvers: 2}
```

Example (medium tier, limit 2): Increment 1 (F1, F2, F3) → split after a critical Bug in F3 (move 1) → F3 fixed and
merged back for one change window (move 2) → a gap in F2 found in T6 and another split proposed (move 3): this one
goes to the engineering lead with the history.

**Early starts between T4 and T5:** the agent may propose T5 Tasks that need only the design or a partial result
(threat model, privacy assessment) while T4 runs; T5 sign-off still needs T4 passed for the increment.

## 11. T8 Operate & Observe

T8 is continuous. It watches the live service and **turns what it sees into proposed work items**.

**Signals:** the nine monitors (policy violations, PII, availability, online score, cost per task, KPI value,
autonomy breaches, upstream deprecation, waiver expiry), incidents, feedback themes. **Readings are tagged with the
agent they come from** (see [`agent-level-metrics.md`](agent-level-metrics.md)), so a proposal can name the agent at
fault, the agent that drifted or the agent no longer used.

**Reflexes stay automatic** (they do not wait for a person, as today): on a safety breach, reduce autonomy or use the
kill switch; on a sev1 incident, roll back through T7. After the reflex, the agent proposes the follow-on work, and
people decide.

**Can propose:**

| Signal | Proposal | Level |
|---|---|---|
| Incidents with one root cause | One Bug, with the incidents linked | Bug, to T3 through T9 (emergency or minor) |
| Drift, cost overrun, KPI shortfall, upstream change | Change candidate to T9 with evidence | Change Feature candidate |
| Feedback theme | Change candidate or new Story candidate | Change Feature candidate |
| Unclear cause | Investigation Spike | Spike |
| Waiver expiring | Task for the owning terminal's owner | Task |
| One agent little used, overlapping another, or costly for its contribution | Evolve, retire or replace candidate for that agent | Change Feature or Agent Retirement candidate |
| Business case no longer holds | Strategic change or use case retirement candidate to T9 | Change Feature candidate |

**Decides:** the service owner for operational items; T9 decides on change candidates.

## 12. T9 Evolve / Retire

**What evolves or retires is an agent, with its harness.** A use case (Epic) holds one or more agents. Each agent's
harness is its code, prompts and playbooks, model configuration, tools and MCP scopes, memory, guardrails, evaluation
harness (golden data, regression pack, judges), monitors, identity and secrets, and its registry and CMDB entries.
Every Change Feature and Agent Retirement Feature names the agents it concerns.

**Signals:** the change candidate's evidence per agent (usage, cost, contribution to KPIs, drift, incidents, overlap
with other agents), impact on items (which Features, Stories, agents), change class, dependent use cases, lifecycle
review due.

**Per agent, the T9 agent proposes one of:**

| Proposal | When the evidence shows | What follows |
|---|---|---|
| Evolve | The agent can get better: drift, quality, cost, a new need | A Change Feature naming the agent; re-entry as below; regression always covers the whole use case, because agents interact |
| Retire | The agent is no longer needed: little used, superseded, overlapping, or not worth its cost | Removal first, then an Agent Retirement Feature (below) |
| Replace | A new agent would serve the need better | A Change Feature that builds the new agent; the old agent is retired after cut-over |

**Re-entry is agent-proposed from the impact, within deterministic boundaries** (decided 2026-12-23). The change
class does not fix the re-entry terminal.

- **The agent assesses the impact** (the existing `change_impact_assessment`): which signed artifacts and work items
  the change alters, in which terminals, and which agents and dependants it touches.
- **It proposes the re-entry:** the terminal or terminals, the level and items, and the path after it (which later
  terminals run in full, as a delta or as regression only), with the evidence. It may propose several re-entry units
  at once, for example a T2 delta for a design change and a T1 Story for new scope.
- **Option 0 is the change class table** below: the spec's class-to-path mapping, shown as the baseline. The agent
  explains where its proposal differs.
- **The product owner decides** (T9 evolve sign-off); each terminal on the path signs off as usual.

**Deterministic boundaries for re-entry** (the platform checks them; the agent can go deeper, never shallower):

1. **No later than the earliest terminal whose signed artifacts the change alters.** If the assessment lists a T2
   artifact, re-entry is T2 or earlier. If a later edit touches an earlier terminal's artifact, the unit is
   re-checked and the agent proposes rework there.
2. **Minimum path by impact**, from conditions in the spec over impact facts:
   - any new package: T4 (at least regression), T6, T7;
   - model version, new tool or memory change: also full T4 on the affected items and a T5 delta;
   - autonomy raised, new data class or new scope: also T1 and a full T5.
3. **Emergency stays a fixed fast path** (T3, T4 smoke, T7, then retrospective T4 and T5 Tasks within the spec's
   deadline). Speed matters more than judgement here; it is a mandatory start.

**Option 0, from the change class (a baseline, not a rule):**

| Class | Option 0 re-entry | Option 0 path |
|---|---|---|
| Minor (prompt wording, retrieval tuning) | T3 | Task bundle in T3, then increment through T4 regression, T6, T7 |
| Moderate (model upgrade, new tool, memory change) | T2 | T2 delta for the affected Stories, then T3, T4, T5 delta, T6, T7 |
| Major (autonomy raised, new scope, new data class) | T1 | New or changed Stories in T1, then the full path |
| Strategic (business case no longer holds) | T0 | Re-qualification of the Epic |
| Emergency (sev1 fix, safety patch) | T3 | Fixed fast path (boundary 3) |

Spec sketch (T9; condition names are examples):

```yaml
reentry:
  baseline: change_classes                    # Option 0
  no_later_than: earliest_altered_artifact    # boundary 1
  minimum_path:                               # boundary 2
    - {when: impact.new_package, require: [T4.regression, T6, T7]}
    - {when: 'impact.model_version || impact.new_tool || impact.memory_change', require: [T4.full_affected, T5.delta]}
    - {when: 'impact.autonomy_raised || impact.new_data_class || impact.new_scope', require: [T1, T5.full]}
```

**Several changes at once:** the agent may propose to bundle changes, including changes of different classes
(decided 2026-12-23), or keep them apart, with the trade-off shown. Rules:

- **Each change keeps its own Change Feature.** A bundle is one increment holding several Change Features, so a
  change can be split out again later (section 10).
- **The bundle takes the deepest re-entry.** It re-enters at the earliest terminal proposed for any of its changes
  and must meet the union of their minimum paths. A prompt change bundled with a model upgrade re-enters where the
  upgrade does and includes the T5 delta.
- **The agent shows the delay.** Bundling a small change with a larger one delays the small one by the larger
  path. The usual reason to accept is one release, one change window and one regression run instead of two.
- **Emergency changes are never bundled.** They keep the fast path (T3, T4 smoke, T7). Their retrospective T4 and T5
  Tasks may join the next planned increment.
- **Strategic changes and retirement are never bundled.** They re-qualify or close the Epic. Other open changes are
  held, re-assessed after the decision, or cancelled by retirement.
- **Decided by** the T9 evolve sign-off role (product owner). The roles of each terminal on the bundle's path still
  sign off there as usual.

### Retiring one agent (the use case continues)

Two linked pieces of work, in this order:

1. **Removal from the running system.** Routing or orchestration changes, and the agent's work moves to another agent
   or to a person. This makes a new package, so it is a Change Feature with at least the minimum path: T3, T4
   regression of the remaining flow, T5 delta (autonomy and data flows change), T6, T7.
2. **Agent Retirement Feature.** The tasks from `retirement_procedure`, scoped to the agent: approve and communicate;
   stop traffic to it and drain or hand off work in flight; revoke its identity, scopes and secrets; dispose of its
   memory and logs under the retention rules; archive its harness for audit; remove it from the registry and CMDB;
   remove its monitors from T8 (T8 keeps watching the other agents); closure note.

**Deterministic boundaries:**

- **No retirement while something depends on the agent without an owner:** other agents in the use case or agents in
  other use cases (CTL-T9-06, scoped to the agent).
- **Traffic is cut only after the remaining system has passed regression,** so the removal increment comes first.
- **Credentials revoked and data disposed are checked per agent** (CTL-T9-04 and 05, scoped to the agent), within the
  tier's `retirement_duration`.
- **Who decides is set in the spec,** for example the business owner and service owner, plus the data owner when the
  agent holds data.

### Retiring the use case

Every agent is retired as above (the removal step is not needed for the last agent), then the Epic closes with the
closure report. It starts by a business decision (terminate) or when the last agent is retired. Decided by the T9
retire sign-off roles (business owner, service owner, data owner).

**Prerequisite for both:** agents need an identity in the data model: an `agent_id`, declared in a T2 agent inventory
and carried through the T7 registry entry and T8 telemetry. This is the same change proposed in
[`agent-level-metrics.md`](agent-level-metrics.md).

## 13. Cross-terminal flows

| Flow | How it works in this design |
|---|---|
| Forward | Proposal at the source terminal, decision, guard check, start |
| Rework | The agent proposes rework with a root cause **per item**, as today; only those items go back; other units carry on |
| Upstream change in flight | Downstream units that read the changed artifact get `evidence_changed` (controls re-checked); the agent proposes continue, pause or rework; a person decides |
| Re-entry from T9 | The Change Feature opens units at the re-entry terminal; its items then follow the normal path |
| Agent retirement | Removal increment through T3 to T7 first, then the Agent Retirement Feature's tasks; T8 keeps watching the other agents |
| Reflex | Platform acts at once (kill switch, rollback); a proposal for follow-on work follows |
| Terminate | Stays a human decision on the Epic, as today |
| Scheduled | T8 reviews and the T9 lifecycle review open automatically (the schedule is the agreement); their findings become proposals |
| Mandatory start | The platform starts the follow-ons listed in the spec (T8 after a T7 pass, emergency fast path, retrospective T4 and T5 Tasks); no proposal or wait |
| Nudge | Eligible too long with no proposal: the agent is asked to propose or explain, the owner is notified |

## 14. Safety rules

1. Only eligible items can be proposed; the tool refuses others.
2. Prerequisites are checked again at start.
3. Every option cites evidence: artifact versions and signal values.
4. Each proposal shows options with trade-offs, not only a recommendation.
5. A rejection needs a reason, which goes back to the agent.
6. Pass order holds per item; the package hash holds from T3 to T7.
7. One deployment per environment at a time.
8. Reflexes never wait for a decision; everything after them does.
9. Existing approvals (sign-off by tier, CAB, stage approval, retire sign-off) are kept; proposals do not replace
   them.
10. Option 0, the rule-based baseline, is shown with every proposal; the agent explains where it differs.
11. Mandatory starts never depend on a proposal; idle eligible work triggers a nudge.

## 15. Research context

- **Gated, continuous ADLC** (Salesforce; IBM): the terminal chain and gates.
- **Agent-to-human packs** (Hassan et al., arXiv 2509.06216): proposals with evidence that people decide on.
- **Framed autonomy** (Calvanese et al., arXiv 2603.18916): the spec's prerequisites and reflexes are the frame; the
  proposals are the autonomy inside it.
- **Sliding scale of autonomy** (arXiv 2510.19692; Dumas et al., arXiv 2601.18833): later auto-agreement of proposals
  for low-risk patterns.
- **Traceability** (AgentOps, arXiv 2411.05285, 2508.02121): the append-only proposal and decision records.

No source found combines agent-proposed work across stages, at a level the agent chooses, with order following from
evidence and decisions by spec-configured roles.

## 16. Spec configuration

Each terminal spec gains a `proposal` block (what the agent reads and may propose) and a `units` block (what it may
take on, with prerequisites and agree roles). Sketch for T4:

```yaml
proposal:
  signals:
    - {id: thresholds_met, from: T4.quality_vs_threshold}
    - {id: critical_bugs, from: T4.defect_log, where: 'severity == "critical"'}
    - {id: rai_met, from: T4.rai_vs_threshold}
  points: [closing, early]
  baseline: outcome_route         # Option 0: the spec's pass route for every eligible item, in sequence
  nudge_after: {low: 5d, medium: 3d, high: 2d}   # example values
  targets:
    - {terminal: T5, levels: [increment]}
    - {terminal: T6, levels: [task], kind: preparation}
    - {terminal: T3, levels: [story, task], kind: rework}
units:
  - kind: increment
    level: increment
    prerequisites:
      - id: PRE-T4-01
        condition: evidence_exists(item.candidate_package.sha256)
      - id: PRE-T4-02
        condition: evidence_exists(T1.eval_thresholds)
    agree: {roles: [qa_eval_lead, engineering_lead], min_approvers: 1}
sign_off: {roles: [qa_eval_lead, product_owner], min_approvers: 2}
```

- Signal names, targets, levels and roles are all spec values; nothing is hard-coded.
- A spec without `proposal` and `units` behaves as today, so terminals move over one at a time.

Mandatory starts sit in the spec of the terminal whose outcome triggers them. Sketch for T7 and T9:

```yaml
# T7
mandatory_starts:
  - {on: pass, start: {terminal: T8, level: live_feature, items: deployed}}
# T9
mandatory_starts:
  - {on: change_class.emergency, start: {terminal: T3, level: change_feature, path: fast}}
  - {on: change_class.emergency, start: {terminal: T4, level: task, kind: retrospective, within: 5d}}
  - {on: change_class.emergency, start: {terminal: T5, level: task, kind: retrospective, within: 5d}}
```

## 17. Data model

| Table | Holds | Append-only |
|---|---|---|
| `work_item` | Every item: kind, level, title, parent (optional), Epic | No (current state; changes recorded as events) |
| `work_item_link` | Hierarchy, `depends_on`, trace, Bug to Story, cross-Epic | No |
| `increment` | Candidate package hash and the items it contains | Yes |
| `work_unit`, `work_unit_item` | A unit: terminal, level, status, and its items | Unit status changes recorded as events |
| `work_proposal`, `proposal_option` | The proposal, its options, signals and evidence | Yes |
| `work_decision` | Who chose what, edits, reason | Yes |
| `item_stage` | Per item and terminal: in progress, passed, excepted, reworked (projection for the board) | No (rebuilt from runs) |

`terminal_run` gains `unit_id`. The rule "one active run per terminal per use case" becomes "an item is in at most one
active unit per terminal" (and one deployment per environment for T7).

## 18. People's view

- **Proposal card** in the inbox: the options side by side, the signals and evidence behind each, what each option
  costs and risks, and controls to choose, edit, reject or defer.
- **Board** by work item and terminal: where each Feature, Story, increment or change is, what it waits on
  (prerequisites, `depends_on`, a decision), and what runs in parallel.
- **Use case timeline:** proposals, decisions and starts in order, from the ledger.

## 19. Measures and autonomy

Per terminal and per signal pattern: share of proposals accepted, edited, rejected, deferred; options chosen;
whether early or parallel starts led to rework; time saved; decision time. These refine the playbook guidance first.
A pattern with high acceptance and low rework can later be **auto-agreed for a risk tier** through a reviewed spec
change, in line with the persona autonomy stages (drafts, proposes, runs routine, runs within bounds).

## 20. Build plan

All as Spec Kit features, each stopping at the spec, plan and tasks gates:

| # | Feature | Delivers |
|---|---|---|
| 1 | Work items | `work_item`, `work_item_link`; T0 spikes and the T1 plan as items |
| 2 | Proposals and decisions at T0 | Signals, the `propose_next_work` tool, proposal in the sign-off pack, decision in the inbox; starts T1 at Epic level and Preparation Tasks; the rest runs as today |
| 3 | Units and guards | Runs per unit, `units` and `agree` in the spec, eligibility, start-time re-check; forward subscriptions retired for converted terminals |
| 4 | T1 to T3 | Feature and Story units, parallel starts, Increments from T3 |
| 5 | T4 to T7 | Increment units, Tasks and Bugs inside, one deployment per environment |
| 6 | T8 and T9 | Agent identity (`agent_id`), monitored events per agent to proposals, Change Features, bundling of changes, agent and use case retirement |
| 7 | Impact and rework per item | Upstream changes re-check downstream units; partial rework |
| 8 | Board, timeline and measures | People's view and the autonomy measures |

Feature 2 is the first real step: small, T0 only, and it starts collecting data on how people respond to proposals
before any parallel runs exist.

## 21. Decisions

| Decision | Choice | Date |
|---|---|---|
| Can an item that is not yet eligible be proposed or agreed in advance? | No: propose only once eligible | 2026-12-23 |
| Who agrees to start work? | Configured per item kind in the target terminal's spec (`agree`) | 2026-12-23 |
| What is a unit? | One or more Features, Stories or Tasks (or Increments, Change Features), bundled by the agent from the work done | 2026-12-23 |
| Does a Story-level unit need its Feature? | No | 2026-12-23 |
| One level per unit? | Yes; a proposal option can hold several units, so people still decide once | 2026-12-23 |
| T0 proposal timing | In the sign-off pack; early proposals only for Preparation Tasks | 2026-12-23 |
| Preparation Tasks | Owned by a role, no terminal run until the terminal that needs it starts | 2026-12-23 |
| Overlap with an existing use case at T0 | Later; not in this design's first features | 2026-12-23 |
| Increments | One per T3 proposal; later split or merge allowed before T7, each making a new hash | 2026-12-23 |
| Increment move limit | Configurable per risk tier in the spec (`increments.max_moves`, `over_limit` roles); over the limit is decided, not refused; no moves during T7 | 2026-12-23 |
| Rules alongside judgement | Option 0 (rule baseline) with every proposal; mandatory starts in the spec; nudge for idle eligible work | 2026-12-23 |
| T9 scope | Evolve, retire or replace per agent with its harness; one agent can retire while the use case continues; use case retirement = every agent retired, then the Epic closes | 2026-12-23 |
| T9 re-entry | Agent-proposed from the impact assessment; Option 0 from the change class; boundaries: no later than the earliest altered terminal, minimum path by impact, emergency fixed | 2026-12-23 |
| Bundling T9 changes | Allowed across classes; deepest proposed re-entry and union of minimum paths; emergency, strategic and retirement never bundled | 2026-12-23 |

## 22. Still open

- **Agent identity:** where agents are first declared (proposed: a T2 agent inventory) and how `agent_id` flows to
  the registry and telemetry; shared with the agent-level metrics note.
- **Nudge times and mandatory start list:** the values per tier and the full list per terminal.
- **Move limit values:** the numbers per tier and the deciding roles (examples given: 3, 2, 1; engineering lead,
  plus risk owner for high tier).
- **Verification scope after a split or merge:** confirm that the QA eval lead decides full versus regression.
- **Preparation Task kinds:** the list per terminal and their owner roles.
- **Early start on draft inputs:** not in this design; revisit if the data shows a need.

## Sources

- [Salesforce, Agent Development Lifecycle](https://www.salesforce.com/au/news/?p=13344)
- [IBM, What is the agent development lifecycle (ADLC)?](https://www.ibm.com/content/adobe-cms/us/en/think/topics/agent-development-lifecycle-adlc)
- [Hassan et al., Agentic Software Engineering (arXiv 2509.06216)](https://arxiv.org/abs/2509.06216)
- [Toward Agentic Software Engineering Beyond Code (arXiv 2510.19692)](https://arxiv.org/pdf/2510.19692)
- [Calvanese et al., Agentic Business Process Management: A Research Manifesto (arXiv 2603.18916)](https://arxiv.org/html/2603.18916)
- [Dumas et al., Agentic Business Process Management Systems (arXiv 2601.18833)](https://arxiv.org/html/2601.18833v1)
- [A Taxonomy of AgentOps (arXiv 2411.05285)](https://arxiv.org/abs/2411.05285)
- [A Survey on AgentOps (arXiv 2508.02121)](https://arxiv.org/html/2508.02121v1)

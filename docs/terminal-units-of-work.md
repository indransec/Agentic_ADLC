# Units of work: agent-recommended, human-agreed starts (T0 to T3)

Status: **replaced** by [`agent-driven-work-lifecycle.md`](agent-driven-work-lifecycle.md), which extends this note
to T0 to T9. Kept for the T0 to T3 detail. Original status: design note, not built (2026-12-23). It describes how work starts today, the proposed model and the
decisions taken so far. Nothing here changes code or specs yet; building it needs Spec Kit features (see the last
section). Sources: `adlc-specs/terminals/T0.yaml` to `T3.yaml`, `adlc-specs/shared/roles.yaml`,
`src/adlc/orchestration/router.py`, `routing.py`, `states.py`, `src/adlc/policy/evidence.py`. Related:
[`agent-level-metrics.md`](agent-level-metrics.md), [`data-dictionary.md`](data-dictionary.md).

This replaces the earlier rule that only one main-chain terminal is open per use case at a time.

## How work starts today

- **Start is by subscription.** Each terminal lists the events it listens for in `trigger.on` (T2 listens for
  `T1.pass`). The router opens a run for every terminal that subscribes to the event (`router.py`,
  `routing.subscribers`).
- **Prerequisites are checked after the run opens.** If any fail, the run sits in `blocked` and checks again when
  another event arrives (`states.py`, `EVENT_RECEIVED` in `blocked`).
- **Upstream evidence comes from the latest closed run** of the upstream terminal (`evidence.py`), so a terminal
  cannot use upstream work until that terminal has finished.
- **The scope of a run is the whole use case.** There are no smaller units, so the lifecycle is linear.

## What a unit of work is

**A unit of work is one or more work items that a terminal takes on together**, chosen from the work done so far:

- one Feature, or a bundle of Features;
- one Story, or a bundle of Stories;
- one Task, or a bundle of Tasks.

There is no fixed size. The agent puts the bundle together from what the work so far makes ready, and a person
agrees to it. The same Feature may reach T2 as a whole while its Stories reach T3 in two separate bundles.

**Baselines are units too.** The T1 requirement baseline (contract and Feature plan) and the T2 architecture
baseline cover the whole Epic, and come before the Feature, Story and Task units that build on them.

## The rule

**A unit of work starts in a terminal only when all three hold:**

1. **Prerequisites met.** Every work item in the unit meets the minimum prerequisites that the target terminal's
   spec sets for that kind of item. The platform checks them; neither the agent nor a person can override them.
2. **Recommended.** A terminal agent recommends the unit, from the work it has done and the evidence it has.
3. **Agreed.** The people the target terminal's spec names for that kind of item agree to it.

**Who recommends:** usually the agent of the terminal whose work makes the items ready. When T1 has signed the
Stories of F1 and F2, the T1 agent recommends what T2 can start. A terminal agent can also recommend further units
for its own terminal, for example the T3 agent splitting a Story bundle into Task bundles that can run side by side.

Parallel or sequential is not a mode anyone chooses. It follows from the rule: units that are agreed and meet their
prerequisites run at the same time; a unit whose items are not ready, or that the agent recommends holding, waits.

| Condition | Who decides | Nature |
|---|---|---|
| Prerequisites met | Platform (policy engine, from the target terminal's spec) | Hard check, per work item, deterministic |
| Recommended | Terminal agent | Judgement: which items to bundle, why now, ordering, evidence, open points, confidence |
| Agreed | Roles configured in the target terminal's spec for the item kind | Approve, reject or edit, for example take an item out of the bundle |

### Order of steps

1. **Eligibility.** The platform works out which work items are eligible for each terminal: their prerequisites
   are met and they are not already in an active unit of that terminal.
2. **Recommendation.** The agent recommends a bundle made **only of eligible items** (decided 2026-12-23). An item
   that is not eligible is shown with the prerequisites it is waiting on; it cannot be recommended or agreed in
   advance.
3. **Agreement.** The configured roles approve, reject or edit the bundle.
4. **Start.** The platform checks every item's prerequisites again, because inputs may have changed since the
   recommendation, and opens a run for the unit with a snapshot of the inputs it starts from.

The agent may add **soft ordering** on top of the prerequisites, for example "hold F3 until F1 is built, so we learn
from it". Once agreed, it is recorded as a `depends_on` link between the work items.

## Rules for a unit

- **One level per unit.** A unit holds Features, or Stories, or Tasks, not a mix, so one set of prerequisites and
  one set of agreeing roles applies.
- **An item is in at most one active unit per terminal.** It can be in units of different terminals at the same
  time (T2 designing S4 while T1 refines S7 of the same Feature is fine; S4 in two T2 units is not).
- **A Story-level unit does not need a Feature.** A Story is eligible on its own record: it does not wait for its
  Feature to be ready, started or passed in any terminal, and it may have no parent Feature at all (a standalone
  Story under the Epic). Features and Stories are two separate ways to size work, not a hierarchy that has to be
  walked.
- **Prerequisites are checked per item.** If a Story's Feature was taken as a whole unit upstream, the Story counts
  as covered by that unit (its Feature's signed design counts as the Story's design). Otherwise the Story's own
  records are checked. A bundle is eligible only when every item in it is.
- **The unit is created when the agent recommends it.** Nothing is created up front from the Feature plan; the plan
  holds work items, and units are formed as work becomes ready.
- **Sign-off is per unit, and pass order holds per item.** A Story cannot pass T3 before it, or its Feature, has
  passed T2.
- **Rework is per item.** A gap found in one Story of a bundle sends rework for that Story only; the rest of the
  unit carries on. If the gap touches a baseline, the rework lists the other units in flight that read the changed
  artifact; they get `evidence_changed` (controls re-checked), and a person decides whether to pause them.

## Work item kinds and prerequisites, T0 to T3

Where work items are created follows the earlier work item decisions: Features and Stories in T1, enabler Stories in
T2, Tasks in T3.

| Terminal | Item kind a unit can hold | Minimum prerequisites per item |
|---|---|---|
| T0 | Epic qualification | Intake text of at least 200 characters; business owner in the directory (PRE-T0-01, 02) |
| T0 | Spike | Linked to an artifact gap; the gap cannot be answered by clarification |
| T1 | Requirement baseline | T0 pass or exception; risk tier and value hypothesis exist (PRE-T1-01 to 03) |
| T1 | Feature, Story | Baseline signed; the item is approved in the plan (a Story may sit under a Feature or directly under the Epic); spikes it depends on resolved or accepted as rolled over |
| T2 | Architecture baseline | T1 baseline signed: NFRs and autonomy levels (PRE-T2-01 to 03, scoped to the baseline) |
| T2 | Feature, Story | Architecture baseline signed; the item's requirements signed in T1, with acceptance criteria |
| T2 | Enabler Story | Architecture baseline signed; the enabler Story approved |
| T3 | Feature, Story | The item's design and tool contracts signed in T2 (PRE-T3-02, scoped to the item); the enablers it depends on built; landing zone ready; template pinned (PRE-T3-03, 04) |
| T3 | Enabler Story | Its design signed; landing zone ready; template pinned |
| T3 | Task | Its Story is in an agreed T3 unit or has passed T3 design checks; the Tasks it `depends_on` are done |

### Example

```
T0  [Epic]
T1     [baseline + F1,F2] ............ [F3]
T2              [baseline] [F1] [F2: S4,S5]   [F2: S6]  [F3]
T3                 [enablers] [F1] [S4,S5]  [S6]  [F3: T-1..T-4] [F3: T-5..T-9]
```

- T1 signs the baseline with F1 and F2. Its agent recommends the T2 baseline, then F1 and F2.
- In T2, F2 is split: S4 and S5 are ready together, S6 waits on a spike.
- F3 waits for F1 through an agreed `depends_on`.
- In T3, the agent splits F3's build into two Task bundles that can run side by side.

## Spec configuration

Each terminal declares the item kinds it can take as units, with the prerequisites and the agreeing roles for each.
Both are **configured in the spec** (decided 2026-12-23), so nothing about a terminal or an item is hard-coded. The
`agree` block follows the shape of the existing `sign_off` block. Sketch for T2:

```yaml
units:
  - kind: architecture_baseline
    level: epic
    prerequisites:
      - id: PRE-T2-01
        condition: 'T1.status in ["pass", "exception"]'
      - id: PRE-T2-02
        condition: evidence_exists(T1.non_functional_requirements)
    agree: {roles: [solution_architect], min_approvers: 1}
  - kind: feature
    level: feature
    prerequisites:
      - id: PRE-T2-U01
        condition: is_signed(T2.baseline)
      - id: PRE-T2-U02
        condition: is_signed(item.requirements)
    agree: {roles: [solution_architect], min_approvers: 1}
  - kind: story
    level: story
    prerequisites:
      - id: PRE-T2-U01
        condition: is_signed(T2.baseline)
      - id: PRE-T2-U03
        condition: is_signed(item.acceptance_criteria)
    agree: {roles: [solution_architect], min_approvers: 1}
  - kind: enabler_story
    level: story
    prerequisites:
      - id: PRE-T2-U01
        condition: is_signed(T2.baseline)
    agree: {roles: [solution_architect, engineering_lead], min_approvers: 1}
sign_off: {roles: [solution_architect, security_officer], min_approvers: 2}
```

- `level` says which work items the kind covers: `epic`, `feature`, `story` or `task`. A unit holds items of one
  level.
- `item.<name>` in a condition refers to each work item in the unit, so one definition serves every Feature, Story
  or Task. When the item's parent was passed as a whole upstream, the parent's record also satisfies it.
- `agree` controls who agrees to start a unit; `sign_off` still controls who passes it.
- Role names come from `adlc-specs/shared/roles.yaml`.
- A spec without `units` behaves as today: one unit, the whole use case, started by `trigger.on`. This lets
  terminals move over one at a time.

## What is recorded

All append-only, one row per step, so the ledger shows why each unit started when it did:

| Step | Recorded |
|---|---|
| Eligibility | Per work item and terminal: prerequisites passed and failed, artifact versions checked |
| Recommendation | Agent, target terminal, items in the bundle, rationale, ordering (`depends_on`), evidence, open points, confidence |
| Agreement | Who, approve, reject or edit, items added or removed, reason |
| Start | Run opened for the unit, with the input snapshot |

Accept, edit and reject rates per agent persona, and how often people change the bundle, feed the autonomy measures
already planned. A later, reviewed spec change could let a low-risk tier agree automatically.

## Effect on the current design

- **A terminal run executes one agreed unit.** The rule of one active run per terminal per use case becomes "an
  item is in at most one active unit per terminal".
- **Forward subscriptions go away for T0 to T3.** Rework, re-entry and terminate stay as events.
- **No run waits in `blocked`.** Prerequisites are checked before a run opens. An item that is not eligible is not
  startable yet, and the board shows what it waits on. This also removes the gap where a blocked T0 has no way out.
- **Evidence is read by item:** each item's own upstream records (or those of the unit that covered it upstream)
  and the baselines, instead of the
  upstream terminal's latest closed run.
- **Work item status comes from units.** A Story is "requirements signed", "designed" or "built" according to the
  units it has passed, in line with the derived status agreed for work items.
- **T4 onwards is unchanged for now.** T3 units hand their packages to the existing T4 one at a time.

## Platform changes

1. **Work item tables:** `work_item` and `work_item_link` (hierarchy, `depends_on`, trace), as planned for work
   items. Plan rows become work items; a Story's parent Feature is optional.
2. **Units:** a `work_unit` table (terminal, level, status), a `work_unit_item` table linking units to work items,
   `terminal_run.unit_id`, and the rule that an item is in at most one active unit per terminal.
3. **Eligibility:** the policy engine evaluates prerequisites per item with `item.*` predicates, counting an
   upstream unit that covered the item's parent, after every artifact save or run close in the use case.
4. **Recommendation:** a `recommend_unit` tool in the T0 to T3 tool scopes, refused when any item is not eligible
   or the bundle mixes levels, plus playbook guidance on how to bundle and what evidence to cite.
5. **Agreement:** an inbox card per recommendation, decided by the roles in the item kind's `agree` block, with the
   option to remove items from the bundle.
6. **Start:** the router re-checks every item and opens the run with the unit and input snapshot.
7. **Rework and impact per item:** rework events carry the items; affected units in flight are listed and
   re-checked.
8. **Spec toolkit rules:** prerequisites refer only to earlier terminals, parents or baselines; no cycles in
   `depends_on`; every item kind is reachable; `agree` roles exist in `roles.yaml`.
9. **Front end:** a board by work item and terminal, showing units, recommendations, agreements and what each item
   waits on.
10. **Docs:** the solution architecture, low-level design, data dictionary, ER diagram and transition diagrams.

## Decisions

| Decision | Choice | Date |
|---|---|---|
| Can an item that is not yet eligible be recommended or agreed in advance? | No: recommend only once eligible | 2026-12-23 |
| Who agrees to start a unit? | Configured per item kind in the target terminal's spec (`agree` block) | 2026-12-23 |
| What is a unit? | One or more Features, Stories or Tasks, bundled by the agent from the work done so far | 2026-12-23 |
| Does a Story-level unit need its Feature? | No: a Story moves on its own record and may have no Feature | 2026-12-23 |

## Still open

- **One level per unit:** proposed here for clear prerequisites and agreement; confirm, or allow mixed bundles
  (for example a Feature plus a Story of another Feature), with the agreeing roles combined.
- **T1 sign-off:** baseline plus the first Features together, then later items in their own units? Or the whole
  plan at once?
- **Early start on draft inputs:** not in this design; prerequisites need signed inputs. Revisit if the data shows a
  need.

## Suggested order of Spec Kit features

1. Work item tables and units on runs, with specs without `units` behaving as today.
2. Eligibility, recommendation and agreement, with the inbox card.
3. Evidence, rework and impact per item.
4. Board view by work item.

Each stops at the spec, plan and tasks gates.

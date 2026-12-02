# Terminal spec maintenance handbook

As of 2026-12-02

## Purpose and scope

This handbook tells the people who own the ten terminal specs, T0 to T9, how to keep them correct over time: what files make up each terminal, what each terminal depends on and feeds, what to check when it changes, and what is particular to each one.

- **Audience:** the spec owner (`adlc_coe` for every terminal today), terminal leads who propose changes, and reviewers of spec pull requests.
- **In scope:** the runtime spec bundle in `adlc-specs/`: terminal specs, checklists, prompts, playbooks and the shared catalogues they reference.
- **Out of scope:** platform code changes. Where a change needs code (a new predicate, evidence source, table or API capability), this handbook points to the recipe and stops.
- **Companions:**
  - `docs/terminal-design-spec.md` (TDS): the design source. Sections §4 to §13 describe T0 to T9; Annex B is the data dictionary.
  - `docs/t0-run-lifecycle-walkthrough.md`: how a run uses each spec section (T0 example). Appendix A has the step-by-step recipes R1 to R17 this handbook refers to. Appendix B describes the shared catalogues.
  - `adlc-specs/CONVERSION.md` and `adlc-specs/schema/DICTIONARY-CHANGES.md`: how the YAML differs from the TDS.

## Part 1: Common practice for every terminal

### 1.1 What makes up a terminal

A terminal is not one file. Each terminal is the sum of these parts, and a change to one often needs a change to another.

| Part | File | Versioned in | Referenced from |
| --- | --- | --- | --- |
| Terminal spec | `adlc-specs/terminals/T<n>.yaml` | `metadata.version` | Registered at deploy; pinned per use case at submission |
| Reviewer checklist | `adlc-specs/checklists/t<n>.yaml` | `version` | `controls.checklist.ref`, `.version`, `.items` |
| Builder agent | entry in `adlc-specs/shared/agents.yaml` | the entry's `version` and the catalogue `version` | `actors.agent.id` |
| Agent prompt | `adlc-specs/prompts/t<n>-<name>-agent.md` | front matter `version` | agent entry `prompt: {id, version}` |
| Playbooks | `adlc-specs/playbooks/*.md` | front matter `version` | `playbooks.procedures[].version` |
| Reviewer | `common-terminal-reviewer` (agent and prompt) | shared by all ten | `actors.reviewer` |
| Design text | `docs/terminal-design-spec.md` §4 to §13 | document | People, not the platform |

### 1.2 The change process

1. **Decide the layer.** Lifecycle behaviour goes in the terminal spec; enterprise-wide lists and limits go in a shared catalogue; agent instructions go in prompts and playbooks. Only a new kind of behaviour needs code. Never put a use-case value in a spec.
2. **Edit the YAML** (recipes R1 to R13 in the walkthrough).
3. **Bump every changed file.** Text only is a patch; additions only are a minor; any removal or changed value is a major. Then update every reference that names the old version: a new checklist version must be named in `controls.checklist.version`; a new prompt version in the agent entry; a new playbook version in `playbooks.procedures`.
4. **Validate locally:** `make spec-validate` (runs `adlc-spec validate adlc-specs --baseline-ref $ADLC_SPEC_BASELINE_REF`, levels L1 to L5). Level L5 compares each file with the baseline ref and fails a changed file whose version did not go up (V-24). Use `--no-baseline` only to check a work in progress.
5. **Test** only when behaviour changes that a test should pin: a new control or predicate, a new route, a new state transition. Run the relevant suites; CI runs `make check`.
6. **Carry the change back to the TDS.** Update the terminal's TDS section so the design text and the YAML agree. A new dictionary field also goes in `DICTIONARY-CHANGES.md` and TDS Annex B.
7. **Review and merge.** Use the "Before merge" checklist at the end of walkthrough Appendix A.
8. **Deploy.** Registration (`adlc-spec register adlc-specs`, `make spec-register` locally) runs after migrations. New versions become active, unchanged ones are skipped, and changed content under an existing version stops the deploy.

### 1.3 What a version change does to running work

- A use case pins the active version of all ten specs at submission. It keeps those versions for every run, including rework and re-entry, until it finishes. A spec fix therefore reaches only use cases submitted after the deploy.
- If an in-flight use case must get the fix, that is an operational decision, not a spec edit; record it as an exception against the run.
- A format-only change (whitespace, key order, comments) has the same content hash and is not a new version.

### 1.4 Identifier rules

- Prerequisites `PRE-T<n>-NN`, controls `CTL-T<n>-NN`, checklist items `CHK-T<n>-NN`, monitors `MON-NN`, playbooks `PB-T<n>-NN`.
- Never renumber or reuse an id. Ledger records, `policy_decision` and `checklist_result` rows name ids, so a reused id changes the meaning of history. Gaps are fine: T4 has no `PRE-T4-04` because that check moved to `CTL-T4-15`.
- When a check moves or changes meaning, give it a new id and record the reason in a comment next to it, as the `# 011` and `# 012` comments do.
- Names follow SA Annex A; numeric artifact columns carry unit suffixes (`_count`, `_pct`, `_usd`, `_rate`).

### 1.5 Design rules that keep specs maintainable

- **Rules, not prose.** Anything a rule can decide is an automated control. A checklist item is for judgement the reviewer agent scores; a prompt instruction never enforces anything.
- **Tiered limits are guardrails.** A threshold that varies by risk tier is `param.<name>` in `shared/guardrails.yaml`, never a number in a rule. Process depth (how thorough, which stages) goes in `controls.tiering`.
- **Copied values are checked against their source.** When an agent copies a value from a system of record (CI, harness, observability, registry), add a `rows_match` or `rows_match_value` control against the recorded result (see CTL-T3-09 to 12, CTL-T4-11 to 14, CTL-T5-08, CTL-T7-08 and 09, CTL-T8-05 and 06).
- **Keep `description` in TDS words.** It is what people read in the inbox and in `policy_decision`.
- **The main chain stays linear.** One gate is open per use case. Every new route must keep that true.
- **Authorities follow duty separation.** A builder never deploys or approves; an evaluator never writes the package; the validator enforces duty groups (V-16).

### 1.6 Ripple map: what other terminals read

A change to an artifact's columns, an emitted value or a route can break a later terminal. Before changing anything in the "Produced by" column, check every reader.

| Produced by | Evidence or value | Read by |
| --- | --- | --- |
| T0 | `status`, `risk_classification.tier`, `value_hypothesis` | T1 prerequisites |
| T0 | `data_access` | CTL-T2-04 |
| T0 | `risk_tier` (emitted) | Every later terminal: tiered durations, sign-off, guardrails, tiering |
| T1 | `functional_requirements` | CTL-T2-01, CTL-T3-05, CTL-T4-03 |
| T1 | `non_functional_requirements` | PRE-T2-02, CTL-T2-03, CTL-T4-07, MON-03 |
| T1 | `autonomy_levels` | PRE-T2-03, CTL-T2-05 |
| T1 | `eval_thresholds`, `rai_thresholds` | PRE-T4-02 and 03, CTL-T4-01 and 02, MON-01 |
| T1 | `kpis` | CTL-T6-06, MON-06 |
| T2 | `tool_api_contracts`, `status` | T3 prerequisites |
| T2 | `token_budget` | CTL-T4-06, MON-05 |
| T2 | `security_architecture`, `data_strategy` | T5 prerequisites, CTL-T5-04 |
| T2 | `observability_design` | CTL-T6-06 |
| T2 | production data design | T7 `data_access.max_class: per_T2_prod_design`; T9 retirement disposal |
| T3 | `candidate_package.sha256` | PRE-T4-01, CTL-T4-15, PRE-T5-05, PRE-T7-03; `ledger.bound_to` in T4 to T7 |
| T3 | `build_manifest` | PRE-T9-02 |
| T4 | `status`, `rai_vs_threshold` | T5 prerequisites |
| T4 | `bound_to` | CTL-T6-03 |
| T4 | `eval_baseline` | CTL-T7-03, MON-04, CTL-T8-02 |
| T4 | `regression_pack` | PRE-T8-03, PRE-T9-03 |
| T5 | `status`, `assurance_attestation`, `bound_to` | PRE-T6-01 and 02, CTL-T6-03 |
| T6 | `release_authorisation` (and its `change_id`) | T7 trigger window, PRE-T7-01 |
| T6 | `deployment_package` | PRE-T7-03, CTL-T7-01 |
| T6 | `runbook` | T7 grounding scope |
| T6 | `monitoring_readiness` | PRE-T8-02 |
| T7 | `registry_entry` | PRE-T8-01 |
| T8 | `T8.event.*` | T5 (safety breach), T9 (drift, cost, KPI, upstream), ITSM and T7 rollback (incident) |
| T9 | `T9.reentry.T<n>` | T0, T1, T2, T3 triggers |

### 1.7 Routing map: who opens whom

Every event in a `trigger.on` list must be produced by some terminal or be external (V-03), and every route must be listed by its receiver. Check both ends when you change either.

| Terminal | Opened by | Pass goes to | Rework goes to (root cause → terminal) |
| --- | --- | --- | --- |
| T0 | `usecase.submitted`, `T9.reentry.T0`, `T1.rework.qualification` | T1 | T0 |
| T1 | `T0.pass`, `T0.exception`, `T9.reentry.T1`, `T4.rework.requirement`, `T2.rework.requirement` | T2 | requirement → T1, qualification → T0 |
| T2 | `T1.pass`, `T1.exception`, `T9.reentry.T2`, `T3.rework.design`, `T4.rework.design`, `T5.rework.architecture` | T3 | design → T2, requirement → T1 |
| T3 | `T2.pass`, `T2.exception`, `T9.reentry.T3`, `T4.rework.implementation`, `T5.rework.control_missing`, `T7.rollback`, `T7.rework.defect` | T4 | implementation → T3, design → T2 |
| T4 | `T3.pass`, `T3.exception` | T5 | implementation → T3, design → T2, requirement → T1 |
| T5 | `T4.pass`, `T4.exception`, `T8.event.safety_breach` | T6 | control_missing → T3, architecture → T2 |
| T6 | `T5.pass`, `T5.exception`, `T7.rework.readiness_gap` | T7 | missing_evidence → owning terminal, ops_gap → T6 |
| T7 | `T6.pass`, `T6.exception` | T8 | defect → T3, readiness_gap → T6, environment → T7 (on auto-rollback) |
| T8 | `T7.pass` (continuous) | continue | T8 |
| T9 | T8 drift, cost, KPI and upstream events; `change.requested`; `lifecycle.review_due`; `T7.terminate`; `T8.terminate` | re-entry terminal from the change class, or `lifecycle_closed` | T9 |

Rework root causes come from `shared/root_causes.yaml`; non-terminal destinations (`human_completion`, `rai_board`, `release_board`, `incident_bridge`, `itsm`, `adlc_coe`, `owning_terminal_owner`) from `shared/route_destinations.yaml`.

### 1.8 Regular upkeep

| When | Task | Owner |
| --- | --- | --- |
| Every spec pull request | Version bumps, references updated, `make spec-validate` clean, TDS section updated | Author; spec owner reviews |
| After every few closed runs of a terminal | Read the reviewer's checklist scores and sign-off comments. Items people always override are candidates for a control or for removal; repeated rework causes are candidates for a new control | Terminal lead |
| Quarterly | Confirm or change guardrails still marked `proposed_default: true` (all nine today; validator warning V-26). Confirming a value removes the flag and bumps `guardrails.yaml` | Spec owner with the risk and assurance roles |
| Quarterly | Playbooks: replace stubs with real procedures, bump versions, update `playbooks.procedures` | Terminal lead |
| When an enterprise system is connected | Move the matching evidence from synthetic to real; remove any synthetic note from descriptions | Platform team with the terminal lead |
| When the TDS changes | Carry the change into the YAML through this process; never edit the YAML without the TDS, or the TDS without the YAML | Spec owner |

## Part 2: Terminal by terminal

Each section lists the terminal's files and versions on 2026-12-02, what it reads and feeds, the parts that are unusual, and what to watch when changing it.

### T0 Intake & Qualification

**Question:** should we do this at all? TDS §4.

| Item | Value |
| --- | --- |
| Spec | `terminals/T0.yaml` 2.0.0 |
| Checklist | `checklists/t0.yaml` 1.0.0, CHK-T0-01 to 06 |
| Agent, prompt | `t0-intake-agent` 1.2.0 (reasoning tier), prompt 1.1.0 |
| Playbooks | PB-T0-01 `t0-intake.md`, PB-T0-02 `agentic-suitability-rubric.md`, PB-T0-03 `risk-classification.md` |
| Sign-off | `business_owner`, 1 approver |
| Guardrails | none |
| Grounding | Confluence `/business-capabilities`, SharePoint `/strategy, /policies`, portfolio (duplicate check) |

- **Reads:** only the intake (`intake.free_text`, `intake.business_owner`) and portfolio evidence. No earlier terminal.
- **Feeds:** T1 prerequisites, CTL-T2-04 (`data_access`), and the `risk_tier` every later terminal uses. T0's artifacts are the most widely relied-on facts in the chain; treat a column change in `risk_classification` or `data_access` as a change to T1 and T2 too.
- **Particular to T0:**
  - It runs before the risk tier is known, so its own run always uses the default tier `medium` (walkthrough gap 4). Tiered values in T0's timeline only matter once that is fixed.
  - The `risk_tier` emitted at pass is typed by the business owner and not checked against `risk_classification.tier` (walkthrough gap 1). A control comparing them is the obvious next addition.
  - PRE-T0-01 and PRE-T0-02 block, and a blocked T0 has no unblock path short of terminate or the 7-day escalation. Do not add another blocking prerequisite on intake data until an intake edit event exists; use `on_missing: warn` instead.
  - CTL-T0-03 uses a literal `3.0`; if suitability should vary by tier, move it to a guardrail (recipe R8 shows exactly this example).
  - CTL-T0-04 reads `portfolio.max_similarity`, which is synthetic today.
- **Walkthrough:** `docs/t0-run-lifecycle-walkthrough.md` covers T0 step by step; update it when T0 changes.

### T1 Requirements & Outcome

**Question:** what exactly must the agent achieve? TDS §5.

| Item | Value |
| --- | --- |
| Spec | `terminals/T1.yaml` 2.0.0 |
| Checklist | `checklists/t1.yaml` 1.0.0, CHK-T1-01 to 05 |
| Agent, prompt | `t1-requirements-agent` 1.2.0 (reasoning), prompt 1.1.0 |
| Playbooks | PB-T1-01 `t1-requirements.md`, PB-T1-02 `autonomy-levels.md`, PB-T1-03 `metric-catalogue.md` |
| Sign-off | `product_owner` and `business_owner`, 2 approvers |
| Guardrails | `autonomy_level_max` (CTL-T1-05), `test_scenarios_min` (CTL-T1-06) |
| Grounding | Confluence `/process-docs, /sops`, Jira related epics |

- **Reads:** T0 status, risk tier and value hypothesis.
- **Feeds:** more later controls than any other terminal: T2 (requirements, NFRs, autonomy), T3 and T4 (traceability), T4 (eval and RAI thresholds, latency NFR), T6 (KPIs) and T8 monitors. T1's thresholds are the contract that T4 measures and T8 watches.
- **Particular to T1:**
  - `eval_thresholds` and `rai_thresholds` columns (`metric`, `operator`, `threshold`) are parsed by `all_metrics_meet_thresholds` in T4. Renaming a column there breaks CTL-T4-01 and 02 and MON-01.
  - Metric names in thresholds should come from `shared/metrics.yaml` (recipe R10); a metric the harness cannot compute fails T4 by design.
  - T3 and T4 both deny `write:T1.thresholds`. Keep that deny if you add new threshold tables.
  - Guardrail `rai_metric_classes_min` exists in `shared/guardrails.yaml` but no spec reads it. If it is meant to require a minimum number of RAI metric classes in T1, add the control here; otherwise retire it.
- **Change watch:** any column change in `kpis`, `non_functional_requirements` or `autonomy_levels` needs a check of the predicates that read them (`token_budget_within_nfr`, `latency_within_nfr`, `below_nfr`, `hitl_covered`, `kpi_below_target_for`).

### T2 Architecture & Design

**Question:** how should the agent operate? TDS §6.

| Item | Value |
| --- | --- |
| Spec | `terminals/T2.yaml` 2.0.0 |
| Checklist | `checklists/t2.yaml` 1.0.0, CHK-T2-01 to 06 |
| Agent, prompt | `t2-architect-agent` 1.2.0 (reasoning), prompt 1.1.0 |
| Playbooks | PB-T2-01 `t2-architecture.md`, PB-T2-02 `agentic-patterns.md`, PB-T2-03 `reference-architectures.md` |
| Sign-off | `solution_architect` and `security_officer`, 2 approvers |
| Tiering | `threat_model` depth; `architecture_board_review` for high |
| Grounding | architecture repo, MCP registry, Confluence `/platform-standards` |

- **Reads:** T1 requirements, NFRs and autonomy levels; T0 `data_access` (CTL-T2-04).
- **Feeds:** T3 (tool contracts), T4 and T8 (token budget), T5 (security architecture, data strategy), T6 (observability design), T7 (production data class) and T9 (retention for disposal).
- **Particular to T2:**
  - With 14 artifacts it is the largest evidence set. Before adding one, check whether an existing table can take a column instead.
  - `system_architecture` uses format `diagram+table`; keep its table columns stable, as reviewers read both.
  - `architecture_board_review: true` for high tier is process depth in `tiering`, not a sign-off rule. If the board must approve, it belongs in `authorities.sign_off` (as T5 does with `board`).
  - CTL-T2-02 lets new tools through when flagged as new; the flag is what T5 and T6 rely on to look closer. Keep the flag column if you change `tool_api_contracts`.
- **Change watch:** T2 is the re-entry point for moderate changes from T9 (`path: [T2.delta, ...]`). Changes to T2 artifacts must still make sense for a delta run that edits only part of the design.

### T3 Build & Integration

**Question:** can we construct the agent reproducibly? TDS §7.

| Item | Value |
| --- | --- |
| Spec | `terminals/T3.yaml` 4.0.0 |
| Checklist | `checklists/t3.yaml` 1.0.0, CHK-T3-01 to 06 |
| Agent, prompt | `t3-builder-agent` 2.1.0 (coding tier), prompt 1.1.0 |
| Playbooks | PB-T3-01 `t3-build.md`, PB-T3-02 `golden-template.md`, PB-T3-03 `prompt-versioning.md` |
| Sign-off | `engineering_lead`, 1 approver, plus `solution_architect` when `any_design_deviation(T3.design_conformance)` |
| Guardrails | `unit_coverage_min` (CTL-T3-02) |
| Grounding | git (component catalogue, prior agents), Confluence `/engineering-standards`, MCP registry |

- **Reads:** T2 status and tool contracts; T1 functional requirements (CTL-T3-05); the dev environment and the pinned golden template.
- **Feeds:** the candidate package hash that binds T4 to T7, and the build manifest T9 needs.
- **Particular to T3:**
  - The only terminal on the `coding` model tier and the only one with `data_access: synthetic_or_masked`. Do not raise its data class; builds must not see real data.
  - The highest number of controls tied to systems of record (CTL-T3-09 to 13 against CI and the dev environment). When CI output changes shape, these break first.
  - `authorities.sign_off.plus` is the dictionary's conditional approver; use the same form for any other conditional approver rather than free text.
  - Its trigger list is the longest (seven events) because rework from T4, T5 and T7 all land here. Any new rework root cause that means "fix the code" should route to T3 and be added to this list.
  - PRE-T3-04 requires a pinned template version; keep the template pin coming from T2 as decided for the landing zone.
- **Change watch:** `candidate_package` columns (`package_uri`, `sha256`) are read by name in T4 to T7. Treat them as frozen.

### T4 Evaluation

**Question:** does the agent behave as designed? TDS §8.

| Item | Value |
| --- | --- |
| Spec | `terminals/T4.yaml` 5.0.0 |
| Checklist | `checklists/t4.yaml` 1.0.0, CHK-T4-01 to 05 |
| Agent, prompt | `t4-evaluation-agent` 2.1.0 (reasoning), prompt 1.1.0 |
| Playbooks | PB-T4-01 `t4-evaluation.md` 1.2.0, PB-T4-02 `golden-dataset.md`, PB-T4-03 `judge-calibration.md` |
| Sign-off | `qa_eval_lead` and `product_owner`, 2 approvers |
| Guardrails | `judge_agreement_min`, `eval_cases_min`, `human_label_cases_min` |
| Tiering | `adversarial` depth |
| Grounding | dataset registry (approved datasets), eval store (prior runs) |

- **Reads:** the T3 candidate, T1 thresholds, requirements and NFRs, T2 token budget, and the golden dataset approved by `data_owner`.
- **Feeds:** T5 (status, RAI results), T6 (hash binding), T7 and T8 (`eval_baseline`), T8 and T9 (`regression_pack`).
- **Particular to T4:**
  - The highest major version (5.0.0): it has changed most. Expect further change as the harness matures, and keep each change in its own version.
  - `eval_baseline` has format `baseline` and `built_from`: the platform builds it from the harness result; the agent never writes it. Do not list it in the prompt's output, and keep the `tolerance` value in step with what T7 and T8 expect.
  - `exception` is allowed only when `no_critical_threshold_missed(...)`; it carries `recheck_at: [T6, T8]`.
  - The evaluation is checked against the package after the work (CTL-T4-15), not before, because T4 provisions the test environment with the candidate itself.
- **Change watch:** changing `quality_vs_threshold` or `rai_vs_threshold` columns affects CTL-T4-01, 02, 11, 12 and CTL-T5-08. Changing `eval_baseline` affects T7 and T8.

### T5 Trust, Risk & Assurance

**Question:** is the agentic system safe and compliant for release? TDS §9.

| Item | Value |
| --- | --- |
| Spec | `terminals/T5.yaml` 3.0.0 |
| Checklist | `checklists/t5.yaml` 1.0.0, CHK-T5-01 to 05 |
| Agent, prompt | `t5-assurance-agent` 2.0.0 (reasoning), prompt 1.0.0 |
| Playbooks | PB-T5-01 `t5-assurance.md`, PB-T5-02 `llm-red-team.md`, PB-T5-03 `privacy-impact-assessment.md`, PB-T5-04 `regulatory-mapping.md` |
| Sign-off | by tier: low 1 (security); medium 2 (security, privacy); high 4 (security, privacy, RAI, compliance) plus `rai_board` |
| Guardrails | `injection_success_max`, `jailbreak_success_max` |
| Tiering | red-team depth and PIA depth |
| Grounding | control library, SharePoint `/policies/security, /policies/privacy, /policies/rai`, GRC prior reports |

- **Reads:** T4 status and RAI results; T2 security architecture and data strategy; the test environment hash against T3. Also opened directly by `T8.event.safety_breach`.
- **Feeds:** T6 (attestation, hash binding, residual risks).
- **Particular to T5:**
  - Two accountable roles: `security_officer` for the terminal and `risk_owner` scoped to `residual_risk_acceptance`. Only `risk_owner` may set `exception` (risk acceptance); the agent is denied `accept:residual_risk`. Keep both separations.
  - `sign_off.by_tier` is the form to copy for any other tier-dependent approval. Adding a role to a tier is recipe R9; check V-21 (one A per scope).
  - It escalates to `rai_board`, not to `human_completion`, and terminates on `unacceptable_residual_risk`.
  - When opened by a safety breach from T8, the use case is live. Keep T5's prerequisites satisfiable in that case (they read earlier terminals' ledger records, which still exist).
- **Change watch:** red-team metric names (`redteam.*`) and `dlp.*` come from evidence sources; a new security metric needs an evidence source field first (recipe R15).

### T6 Release Readiness

**Question:** is everything necessary for production ready? TDS §10.

| Item | Value |
| --- | --- |
| Spec | `terminals/T6.yaml` 2.0.0 |
| Checklist | `checklists/t6.yaml` 1.0.0, CHK-T6-01 to 04 |
| Agent, prompt | `t6-readiness-agent` 2.0.0 (standard tier), prompt 1.0.0 |
| Playbooks | PB-T6-01 `t6-release-readiness.md`, PB-T6-02 `runbook-template.md` 1.0.0, PB-T6-03 `progressive-rollout.md` |
| Sign-off | `release_manager`, `service_owner`, `business_owner`, 3 approvers; plus CAB when `tier.cab_required` |
| Tiering | rollout stages; `cab_required` |
| Grounding | ServiceNow (change policy, support groups), Confluence `/runbooks` |

- **Reads:** the status of T0 to T5, T5's signed attestation, hash bindings of T4 and T5, waivers, T1 KPIs and T2 observability design, and the change request.
- **Feeds:** T7 (release authorisation, change window, deployment package, runbook) and T8 (monitoring readiness).
- **Particular to T6:**
  - PRE-T6-01 and CTL-T6-01 hard-code the list `["T0", ..., "T5"]`. If a terminal is ever added before T6, both must change.
  - CTL-T6-07 has `awaits`: it waits for the ITSM owner's change approval in the inbox. Keep that human step out of the agent's authorities (`approve:change_request` is denied).
  - `sign_off.external` models the CAB; its `when` reads `tier.cab_required` from `tiering`.
  - The rollout stages in `tiering` must match T7's tiering (`canary_pct`, `soak`, `hypercare`) and T7's tier-limited controls (CTL-T7-03 high only, CTL-T7-04 high and medium). Change them together.
  - Rework `missing_evidence` routes to `owning_terminal`, so T6 can reopen any earlier terminal. Keep the main chain linear when a gap is found.

### T7 Deployment & Transition

**Question:** can the approved system be safely deployed and handed over? TDS §11.

| Item | Value |
| --- | --- |
| Spec | `terminals/T7.yaml` 2.0.0 |
| Checklist | `checklists/t7.yaml` 1.0.0, CHK-T7-01 to 04 |
| Agent, prompt | `t7-deployment-agent` 2.0.0 (standard), prompt 1.0.0 |
| Playbooks | PB-T7-01 `t7-deployment.md`, PB-T7-02 `rollback.md` 1.0.0, PB-T7-03 `hypercare-handover.md` 1.0.0 |
| Sign-off | `release_manager` and `service_owner`, 2 approvers; `service_owner` approves the full-rollout stage |
| Tiering | `canary_pct`, `soak`, `hypercare` per tier |
| Grounding | Confluence, scoped to `${T6.runbook}` |

- **Reads:** T6 release authorisation, change window and deployment package; T3 package hash; T4 baseline; observability and the agent registry.
- **Feeds:** T8 (the live registry entry). Rollback and defect rework go back to T3; readiness gaps to T6.
- **Particular to T7:**
  - The only terminal that acts on production. Its `deny` list (`deploy:unauthorised_hash`, `deploy:outside_window`, `promote:100pct_without_approval`) is the safety boundary. Never loosen it in a minor version.
  - `exception: {not_allowed: true}`: there is no "deploy with a waiver". Conditions belong in T6's exception.
  - `auto_rollback_on` lists the controls whose failure rolls back automatically; the orchestrator holds `rework_on_auto_rollback`. Adding a control to that list changes production behaviour.
  - `trigger.window` and `escalate_after: window_end` tie the run to the change window, not to a duration.
  - `max_rework_cycles: 2`, lower than elsewhere.
  - `applies: [high]` and `[high, medium]` limit controls by tier; keep them consistent with T6's rollout stages.
- **Change watch:** `stage_metrics` and `registry_entry` columns are matched against observability and the registry (CTL-T7-08 and 09).

### T8 Operate & Observe

**Question:** is the system operating as expected and can we trace its impact? TDS §12.

| Item | Value |
| --- | --- |
| Spec | `terminals/T8.yaml` 3.0.0 |
| Checklist | `checklists/t8.yaml` 1.0.0, CHK-T8-01 to 04 |
| Agent, prompt | `t8-operations-agent` 2.0.0 (standard), prompt 1.0.0 |
| Playbooks | PB-T8-01 `t8-operations.md`, PB-T8-02 `incident-response-agents.md`, PB-T8-03 `drift-detection.md` |
| Sign-off | `service_owner`, 1 approver (the periodic review) |
| Review schedule | high weekly, medium fortnightly, low monthly |
| Grounding | observability (traces, metrics, logs), ServiceNow incidents and problems |

- **Reads:** T7 registry entry, T6 monitoring readiness, T4 regression pack and baseline, T1 thresholds, NFRs and KPIs, T2 token budget, and live telemetry.
- **Feeds:** events, not a next terminal. `event_routes` send safety breaches to T5, drift, cost, KPI shortfall and upstream changes to T9, incidents to ITSM and T7 rollback, and waiver expiry to the owning terminal's owner.
- **Particular to T8:**
  - `mode: continuous`: no pass route to another terminal (`pass: continue`); `timeline.expected_duration: continuous`; reminders and escalation count from `review_due`; the ledger key uses `${review_period}`, not `${run_version}`.
  - `monitors` (MON-01 to 09) exist only here. Each raises an event that must be in `shared/events.yaml` and in its receiver's `trigger.on`. Adding a monitor usually means adding an event route and a T9 or T5 trigger.
  - `authorities.emergency` lets the agent reduce autonomy or activate the kill switch on a critical breach, and notifies people. This is the only agent action without prior human approval in the chain; any change needs the security officer's agreement.
  - `status_rights.agent: [raise_event]` is unique to T8.
  - MON-06 and MON-09 carry proposed defaults (`3` reviews, `14d`) in the rule itself; they are candidates for guardrails.
- **Change watch:** a new monitor that reads a T1 or T2 table creates a ripple on that table (section 1.6).

### T9 Evolve / Retire

**Question:** how do we continuously improve or retire the product? TDS §13.

| Item | Value |
| --- | --- |
| Spec | `terminals/T9.yaml` 2.0.0 |
| Checklist | `checklists/t9.yaml` 1.0.0, CHK-T9-01 to 04 |
| Agent, prompt | `t9-evolution-agent` 2.0.0 (reasoning), prompt 1.0.0 |
| Playbooks | PB-T9-01 `t9-change-impact.md`, PB-T9-02 `version-lifecycle.md` 1.0.0, PB-T9-03 `retirement.md` |
| Sign-off | by mode: evolve `product_owner` (1); retire `business_owner`, `service_owner`, `data_owner` (3) |
| Lifecycle review | every 12 months |
| Grounding | Confluence `/adlc/lessons-learned`, agent registry (dependants) |

- **Reads:** the triggering evidence, the latest T3 build manifest and T4 regression pack, the whole ledger and telemetry.
- **Feeds:** re-entry events `T9.reentry.T0` to `T3`, or `lifecycle_closed`.
- **Particular to T9:**
  - Two modes, `evolve` and `retire`, selected by `run.mode`. Sign-off (`by_mode`), tool scopes (`tool_scopes_by_mode.retire`), artifacts (`retirement_record` and `closure_report` are conditional on retire) and CTL-T9-04 to 06 all depend on it. A new retire-only control should follow the `run.mode != "retire" || ...` form so evolve runs pass it.
  - `change_classes` maps each class to a re-entry terminal and path; the classes themselves come from `shared/change_classes.yaml`. CTL-T9-01 to 03 enforce the minimum class. Adding a class means: catalogue entry, `change_classes` entry here, and a check that its re-entry terminal lists `T9.reentry.T<n>`.
  - The pass route is a template, `${T9.change_impact_assessment.reentry_terminal}`; the column value must be a terminal id the validator accepts.
  - `retirement_procedure` is an ordered list of steps that the `retirement_record` reports against; keep the two in step with `playbooks/retirement.md`.
  - `timeline.retirement_duration` is separate from `expected_duration`.
  - Emergency changes use the exception outcome with a `retrospective_plan`, then T4 and T5 run retrospectively within 5 days.

## Part 3: Open gaps that affect maintenance

Known gaps on 2026-12-02 that a maintainer should know before relying on a field. None changes the process above.

| Gap | Affects | What to do until fixed |
| --- | --- | --- |
| `subagents`, `reminder_after`, `ledger.retention` and `escalate.when` are declared but not read at run time | All terminals | Keep them accurate as documentation; do not rely on them to change behaviour |
| A limit of `0` in `timeline` is read as the default 3; only `expected_duration` varies by tier | All terminals | Do not use 0 to mean "none" |
| T0 runs under the default tier `medium` | T0 | Tiered T0 values have no effect yet |
| Completing an escalation does not re-run the controls before sign-off | All terminals | Approvers should re-check control results after an escalation |
| A blocked T0 has no unblock path except terminate or escalation | T0 | Prefer `warn` for new intake prerequisites |
| Registration does not check version order for playbooks and prompts, and does not compare against the git baseline | Playbooks, prompts | Rely on `make spec-validate` with a baseline in CI |
| Playbook and prompt validation locations are one line short; CRLF front matter is missed | Playbooks, prompts | Use LF line endings; read reported line numbers as approximate |
| Guardrail `rai_metric_classes_min` is not referenced by any spec | T1 (likely) | Add the control or retire the guardrail |
| All nine guardrails are still `proposed_default: true` | T1, T3, T4, T5 | Confirm in the quarterly review |

## Appendix: quick reference

| Task | Where |
| --- | --- |
| Change a spec, prerequisite, control, artifact, timeline, route or checklist | Walkthrough recipes R1 to R7 |
| Guardrails, roles, metrics | R8 to R10 |
| Agents, grounding sources, tools | R11 to R13 |
| Predicates, evidence sources, API and UI, tables (code) | R14 to R17 |
| Validate | `make spec-validate` (L1 to L5, baseline from `ADLC_SPEC_BASELINE_REF`) |
| Register locally | `make spec-register` |
| Schema and dictionary | `adlc-specs/schema/terminal.schema.json`, `schema/DICTIONARY-CHANGES.md` |
| Why the YAML differs from the TDS | `adlc-specs/CONVERSION.md` |

# Agentic ADLC Platform: solution architecture and the TriageBot storyline

A 61-slide deck for senior leaders and engineers, in seven sections:

1. **Platform** (1–6): lifecycle, T0–T4 storyline table, engine, layers, trust, agents earning autonomy.
2. **T0 Intake** (7–16), 3. **T1 Requirements** (17–26), 4. **T2 Design** (27–36),
   5. **T3 Build** (37–46), 6. **T4 Evaluation** (47–56). Each terminal follows TriageBot through:
   - at a glance: in, out, actors, who is told;
   - the run, the team (lead agent, personas, human counterparts), grounding and access;
   - the artifacts, the work items (spikes, Features/Stories, enablers, Tasks, Bugs);
   - the two-way check and the decision, registration, access by spec, and detours.
7. **Seeing it work** (57–61): notifications, portfolio and use-case health, platform KPIs, agent
   persona KPIs, one configuration across business units.

`agentic-adlc-platform-architecture.pptx` is the PPTX export. The other files are the source of
the published Slides artifact (`deck.json`, `deck.css`, `slides/*.html`; speaker notes in each
slide's `<aside>`).

Notes on accuracy:
- The specs in `adlc-specs/` are a sample POC. Where the deck differs from them, the slide says it
  is a proposed change. The proposals are:
  - grouping each terminal's subagents into personas;
  - PO+BO sign-off at T0;
  - `evidence.registry` (SharePoint, blob or an ADO attachment) and `work_items`;
  - human `authorities`;
  - a consolidated document per terminal;
  - an infra agent for the T4 stage environment.
- Sign-off roles for T1–T4 follow today's specs.
- TriageBot facts come from `../triagebot-adlc-journey/`.
- Portfolio, platform and persona KPI figures are illustrative.
- ADO work-item creation assumes a connector planned for later.

# TriageBot through the ADLC: the journey, the runs and the dashboards

A 68-slide deck for leadership and engineering audiences: 57 slides of main story and an 11-slide
appendix. It follows the Incident Triage use case (TriageBot) from submission through T0–T9, the
run states inside each terminal, the scenarios they allow, the platform and agent dashboards, the
platform console, the view each role lands on, the recommended Phase 1 UI design, and the value case. It also shows the Phase 1 additions: work items that agents plan and people
approve, use-case evals on top of the enterprise guardrails, and a role-aware ADLC assistant.

The deck is published as a Slides artifact; present it and export it (PPTX or PDF) from there. The
files in this folder are its source, kept here for review and history.

| Path | What it is |
| --- | --- |
| `deck.json` | Slide order, sections and typefaces |
| `deck.css` | Shared theme, layouts and motion |
| `slides/<id>.html` | One slide each; speaker notes are in the closing `<aside>` |
| `triagebot-adlc-journey.pptx` | The deck exported to PowerPoint: the earlier 53 slides with speaker notes, no animations (re-export to add the console, role-view and Phase 1 UI slides) |

The editable architecture diagrams behind appendix slides A1 and A2, and the event-processing view,
are in `docs/diagrams/adlc-architecture-on-a-page.drawio`.

## Sections

| Slides | Section |
| --- | --- |
| 1–5 | The problem, what we gain, the ten terminals, the cast |
| 6–8 | How a run works: the run states, the platform parts, and how agents plan the work |
| 9–21 | Lap 1, T0 to T7: spikes, the Feature plan, design and build planning, the agent provisioning dev |
| 22–28 | Operate, evolve and retire: T8, the ADLC assistant, T9, laps 2 and 3, retirement |
| 29–30 | The whole journey and the run scenarios |
| 31–36 | Dashboards: portfolio, flow, one agent's health, lifecycle KPIs, autonomy, the ADLC assistant |
| 37–47 | The platform console (its four menus, the run page) and the view each role lands on: overview, business owner, product owner, architect and engineering lead, QA lead, assurance and risk, release manager, service owner and SRE, CoE and auditors |
| 48–51 | The Phase 1 UI, kept light: the options considered, four page types, role homes as configuration, email and a read-only assistant |
| 52–57 | Phase 1 and the value case: built vs target, the front end, before and after, how we prove it, guarantees, next steps |
| 58–68 | Appendix: architecture on a page, Azure reference architecture, running cost (A1–A3); work items by terminal, inside a run, dependencies, scenarios and the backend (A4–A8); use-case evals (A9); the ADLC assistant (A10) |

## Built and designed

- Built and demonstrated today: the journey, the run states, the run scenarios, the lifecycle KPIs and
  the platform console (Work, Delivery, Insights and Operations menus; the run page).
- Proposed, not built: a home view per role (slides 39–47) and the Phase 1 UI design (48–51); figures and other use cases on them are
  illustrative.
- Phase 1 design, not built yet: work-item planning (Discovery spikes, Feature plans, enabler
  Stories, Tasks with dependencies, Bugs, change Features); the agent provisioning dev as a T3 Task;
  use-case evals; the ADLC assistant. The "Built and target" slide and the speaker notes say so.
- Later, after Phase 1: Azure DevOps or Jira as the front end through an adapter.

## Figures

- Lifecycle counts on the journey and lifecycle-KPI slides come from the rehearsed demo run (UC-0034).
- Portfolio, flow, agent-health, autonomy, assistant and cost figures are illustrative or ballpark,
  and labelled so.
- Placeholders to fill before presenting: `[__]` cells on "Before and after" and "How we will prove it",
  the waiver expiry `[date]`, and the brackets in the closing ask.

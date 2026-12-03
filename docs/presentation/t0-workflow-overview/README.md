# T0 Intake & Qualification: the workflow at a glance

A 22-slide conceptual (qualitative) deck for directors and senior directors, and for the
engineering team. It shows T0 without technical detail:

- scope, and input, processing logic and output;
- personas and designations (RACI from `adlc-specs/terminals/T0.yaml`), the agent team (intake
  agent, five specialist personas, independent reviewer), the platform, and who carries what;
- the five stages, the run's states, the pack, where things are kept, and the spec view
  (which settings are configurable);
- guardrails, detours and the clock;
- what the ADLC portal tracks and who can see it, each person's path through the portal, and
  TriageBot through T0 state by state;
- value and next steps.

The deck is published as a Slides artifact; present and export it (PPTX or PDF) from there. These
files are its source. For the step-by-step technical version see `../t0-run-lifecycle-triagebot/`.

Notes on accuracy:
- The five personas are named in the T0 spec; today one intake agent covers all five.
- Next-step owners on the last slide are proposals for discussion.
- Designations (job titles) are examples for TriageBot; the platform assigns work by role.
- TriageBot's answer and risk tier come from the reference use case; its check results and
  reviewer view are the expected path, not a recorded run.

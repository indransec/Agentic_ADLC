# TriageBot at T0: how a terminal run works

A 25-slide deck for business and engineering audiences. It follows the TriageBot use case (IT
Service Desk Triage, `data/reference_usecases/it-service-desk.yaml`) through one T0 Intake &
Qualification run. Each step shows three things side by side:

- what the person sees in the React web app;
- what the platform does behind the screen;
- the lines of `adlc-specs/terminals/T0.yaml` that drive it.

It then walks the seven other paths a T0 run can take before it closes.

The deck is published as a Slides artifact; present and export it (PPTX or PDF) from there. The
files in this folder are its source, kept here for review and history.

| Path | What it is |
| --- | --- |
| `deck.json` | Slide order, sections and typefaces |
| `deck.css` | Shared theme (palette from `docs/presentation/triagebot-adlc-journey`) |
| `slides/<id>.html` | One slide each; speaker notes are in the closing `<aside>` |
| `t0-run-lifecycle-triagebot.pptx` | The deck exported to PowerPoint: all 25 slides with speaker notes (re-export after changing the slides) |

## Sections

| Slides | Section |
| --- | --- |
| 1–4 | The question T0 answers, the people (RACI from the spec), the three layers (spec, platform, web app), the nine spec sections and who reads them |
| 5–13 | The happy path: the run map, then steps 0 to 7 (submission, opening and prerequisites, build, controls, review, sign-off, close and hand-off to T1), and a recap tracing each decision to a YAML line |
| 14–22 | The scenarios: clarification, blocked, automatic retry, escalation, rework, exception, terminate, and all of them on one page |
| 23–25 | Five properties of every run, six open points with proposed fixes, and the API operations behind each screen |

## Sources and accuracy

- Behaviour, states and tables come from `docs/t0-run-lifecycle-walkthrough.md` and the code on
  branch `022-react-web-app`. Screen mock-ups use the real page titles, labels and messages of
  `web/src/pages/`.
- TriageBot values come from the reference use case: the intake text, the clarification answer and
  risk tier `low`. Control results, the reviewer finding and use case number UC-0001 are expected
  or illustrative, not a recorded run.
- Placeholders to fill before presenting: the waiver expiry `[date]` on the exception slide.
- Branch-specific points: on this branch a T0 exception emits no risk tier (fixed on
  `fix/prerequisite-status-lint`, rule V-39). The open-points slide lists that gap and the others.

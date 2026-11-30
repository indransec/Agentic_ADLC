# ADLC console walkthrough (prototype)

A clickable walkthrough of the ADLC console for all eleven roles: each role's home, the run pages
they sign, the shared use-case plan with rights by role, and the ADLC CoE's platform administration.
It is a design prototype with sample data. It has no backend and stores nothing; reloading the page
resets it.

Everything is in one file, `index.html`: markup, styles and script. The only external request is
Google Fonts (Inter, Space Grotesk); without network access the page falls back to system fonts and
works the same.

## Run it

| Where | How |
| --- | --- |
| Any computer | Open `index.html` in a browser (double-click) |
| Local web server | `python3 -m http.server 8080` in this folder, then open http://localhost:8080 |
| Static hosting | Upload `index.html` as-is to Azure Static Web Apps, an Azure Storage static website, GitHub Pages, IIS or Nginx; no build step |
| Container | `docker build -t adlc-walkthrough .` then `docker run -p 8080:80 adlc-walkthrough` |
| Teams or Confluence | Host it as above, then add the URL as a Teams "Website" tab or a Confluence iframe or HTML macro |

SharePoint and OneDrive usually download HTML files instead of running them; link to a hosted copy.

Browser support: current Chrome, Edge, Firefox and Safari (the colours use CSS `light-dark()`,
available since 2024). Deep links work with `#<page>`, for example `index.html#plan` or
`index.html#coe-dlq`.

## What it shows

- Roles: business owner, product owner, solution architect, engineering lead, QA lead, security
  officer, risk owner, release manager, SRE and service owner, ADLC CoE, auditor.
- The same TriageBot plan for every role: allowed actions are live, others are locked and say who
  can act and why; restricted assurance detail is visible only to the security officer, risk owner
  and auditor.
- Platform health, dead letters, reprocess and retrigger, and specs and access appear only for the
  ADLC CoE.

Pages marked "New in Phase 1" are proposed; the rest exist in the console today in a simpler form.
TriageBot follows the deck in `docs/presentation/triagebot-adlc-journey`; other use cases, people
outside the deck's cast, ids and figures are illustrative.

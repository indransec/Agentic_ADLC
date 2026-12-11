# Feature Specification: In-Process Grounding with a Real SharePoint Source

**Feature Branch**: `023-sharepoint-grounding`

**Created**: 2026-12-01

**Status**: Draft

**Input**: User description: "In-process grounding sources with a real SharePoint backend. Replace
the feature 008 knowledge MCP transport with an in-process caller behind the existing
KnowledgeCaller seam that routes each source to a configured backend: the local synthetic folder,
or a new SharePoint Online backend. That backend signs in as an app with a certificate and can
reach only the sites an admin grants. Logical grounding scopes map to sites in settings. The
caller enforces scope and maximum data class itself. Data class comes from sensitivity labels, and
unlabelled files are refused. The 008 result shape is kept, with web URL and version added, and
the retrieved text is stored by hash. Throttling is retried. An unreachable source is reported to
the agent. Access stays governed by authorities, and the tool list shown to the model is filtered
by the run's tool scopes. Startup refuses incomplete configuration. The knowledge MCP server
becomes optional. Out of scope: an org-wide gateway, on-behalf-of access, other real sources, and
renaming the mcp: prefix."

## Context

Feature 008 grounds the T0 to T2 agents through a read-only knowledge MCP server. The server
covers a synthetic document folder and is reached with one shared token. Feature 008 designed the
server so that connecting a real source would be "a configuration change". In practice, the
MCP servers Microsoft offers do not fit:

- The SharePoint Embedded MCP server is a local developer tool.
- It reads SharePoint Embedded containers and public Microsoft Learn documentation, not
  SharePoint sites.
- It signs in interactively.

A shared knowledge server would also let any other client that holds the token read whatever the
server can reach. Decision of 2026-12-01: the platform reads grounding sources **in-process**,
behind the agent runtime's existing knowledge caller interface. SharePoint Online is the first
real source. Access stays governed by the terminal spec's authorities, exactly as today.

T0 is the reference terminal. Its agent (`t0-intake-agent`) has `sharepoint_search` and
`sharepoint_read`, its grounding scope for SharePoint is `/strategy, /policies`, and its data
access ceiling is `internal`.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - T0 agent grounds on real strategy and policy documents (Priority: P1)

The CoE configures SharePoint as a real source and grants the platform read access to the
strategy and policies sites. A business owner submits a use case. The T0 agent searches and reads
the real documents within T0's grounding scope and cites them in its artifacts. The business
owner sees each citation with a link to the document in SharePoint.

**Why this priority**: This is the reason for the feature. Without it, every T0 recommendation
rests on synthetic content.

**Independent Test**: Configure the SharePoint source against a test tenant, or a recorded
stand-in, that holds labelled documents in two granted sites and one site that was not granted.
Run T0 for a reference use case. The agent's retrievals and citations come only from the granted
sites in scope, carry `synthetic = false`, and show the document link and version.

**Acceptance Scenarios**:

1. **Given** SharePoint is configured as a real source and T0's scope maps to the strategy and
   policies sites, **When** the T0 agent searches, **Then** results come only from those sites
   and each result has a document, section, title, snippet, content hash, data class, document
   link, document version and `synthetic = false`.
2. **Given** the agent read a section and cited it, **When** the run reaches sign-off, **Then**
   the citation shows the document's title and link, and the content hash matches the text the
   agent read.
3. **Given** a document in scope whose sensitivity label maps to a class above `internal`,
   **When** the agent searches or reads, **Then** that document is never returned.
4. **Given** a document in scope with no sensitivity label, or a label that is not mapped,
   **When** the agent searches or reads, **Then** that document is never returned.

---

### User Story 2 - Access stays governed by the terminal's authorities (Priority: P1)

The CoE controls what an agent may read only through the terminal spec (tool scopes, deny list,
grounding scope, maximum data class) and the agents catalogue, as today. Changing the transport
must not open any new path around those controls.

**Why this priority**: Constitution IV and XI. Removing the knowledge server removes one of the
two places that enforced scope and class, so the platform must still enforce both.

**Independent Test**: With the in-process caller active, run the 008 and 004 authorization tests
and the scope and class tests. Then try a call for a source the spec does not grant, a scope
outside the grounding entry, and a document above the class ceiling. All three are refused with a
reason and recorded.

**Acceptance Scenarios**:

1. **Given** a terminal spec whose tool scopes do not grant a source, **When** a run of that
   terminal starts building, **Then** the tool list shown to the model does not include that
   source's tools.
2. **Given** an agent tries to call a tool its terminal does not grant anyway, **When** the call
   is made, **Then** it is refused before any source is contacted, and the refusal and its
   reason are recorded.
3. **Given** a model's call that includes scope or class arguments, **When** the call is
   handled, **Then** those arguments are ignored and the spec's grounding scope and ceiling are
   used.
4. **Given** the platform's app identity has been granted only the strategy and policies sites,
   **When** any request reaches another site, **Then** SharePoint refuses it and nothing is
   returned. This is the third layer of protection.

---

### User Story 3 - Citations stay verifiable after documents change (Priority: P2)

An auditor reviews a closed T0 run months later. The SharePoint documents it cited have since
been edited. The auditor can still see the exact text the agent read and prove it matches the
cited hash.

**Why this priority**: Constitution V (evidence-first). A hash alone is not enough evidence once
the source changes.

**Independent Test**: Run T0, close the run and then change a cited document. The run detail
still shows the retrieved text for each citation. The text's hash equals the citation's content
hash, and the document version recorded at retrieval differs from the current one.

**Acceptance Scenarios**:

1. **Given** the agent retrieved a section, **When** the retrieval is recorded, **Then** the text
   returned to the agent is stored once under its content hash, and the retrieval keeps the
   document link and document version.
2. **Given** a cited document was later changed or deleted in SharePoint, **When** someone views
   the citation, **Then** the stored text and the version it came from are shown.

---

### User Story 4 - Operators configure sources safely (Priority: P2)

A platform operator chooses, per source, whether it reads the local synthetic folder or the real
system. They provide SharePoint's settings: tenant, app identity, certificate, scope-to-site
mapping and label-to-class mapping. A dev or demo environment keeps working with no real source
and no knowledge server.

**Why this priority**: The demo and tests must not depend on a tenant, and a misconfigured
production environment must fail at startup, not during a gate.

**Independent Test**:

- Start the orchestrator with SharePoint set to the real backend but the certificate missing. It
  refuses to start and names the missing setting.
- Start it with only local backends and no knowledge server running. T0 grounding works over the
  synthetic folder.

**Acceptance Scenarios**:

1. **Given** a source configured for the real backend with any required setting missing,
   **When** the orchestrator starts, **Then** it refuses to start and names what is missing.
2. **Given** a grounding scope item in a registered spec that has no site mapping for a real
   source, **When** the orchestrator starts, **Then** it refuses to start and names the scope
   item.
3. **Given** all sources use the local folder, **When** T0 runs, **Then** grounding behaves as in
   feature 008 without the knowledge server, and results carry `synthetic = true`.
4. **Given** the knowledge MCP server is still configured and no in-process backends are,
   **When** the orchestrator starts, **Then** it uses the knowledge server as today.

---

### Edge Cases

- **SharePoint throttles a request.** The call is retried with back-off within the tool's time
  limit. If that limit runs out, the agent receives "source unavailable: sharepoint". This
  replaces 008's "no retry inside the attempt" default for real sources only.
- **SharePoint cannot be reached, or credentials are rejected at call time.** The agent receives
  "source unavailable: sharepoint". The attempt does not fail on that account; the agent may
  continue with other sources or ask a clarification. An operational alert is raised, at most
  once per source per 15 minutes.
- **A file type cannot be turned into text** (images, archives, unknown formats). The file is
  skipped and never returned. The search note says how many results were skipped.
- **A very large document.** A read returns at most 8,000 characters per call, marked as cut, as
  in feature 008.
- **A document whose label changes between search and read.** The read uses the label at read
  time. A document that has become too sensitive is refused with "out of scope".
- **The same text retrieved twice.** It is stored once, since content is addressed by hash.
- **Document content that tries to instruct the agent.** It is passed only as data blocks, as in
  feature 008, and never as instructions (constitution XI).
- **A spec grounding item that names a scope the mapping lacks, added after startup** by a new
  spec version. The run's calls for that scope are refused with a reason naming the unmapped
  scope. Nothing is searched outside the mapping.

## Requirements *(mandatory)*

### Functional Requirements

**Transport and routing**

- **FR-001**: The agent runtime MUST be able to answer knowledge tool calls in-process, without a
  knowledge server, through the same interface the knowledge tools use today.
- **FR-002**: Each source named in the MCP server catalogue with host `knowledge` MUST be
  configurable, per environment, to one backend: the local document folder or a real system. For
  this feature, the only real system is SharePoint Online.
- **FR-003**: The local folder backend MUST behave as the feature 008 server does: the same
  search ranking, section reads, caps, scope rules, class rules and synthetic flag.
- **FR-004**: When no in-process backend is configured, the platform MUST keep using the knowledge
  MCP server as today. The server MUST NOT be required otherwise.

**Authorities and enforcement**

- **FR-005**: Every knowledge call MUST still pass the policy engine's authorization against the
  run's pinned spec (tool scopes, deny list, run binding, mode) before any backend is contacted
  (constitution IV).
- **FR-006**: The in-process caller MUST enforce the spec's grounding scope and maximum data class
  on every search and read, and refuse what falls outside either. An unknown class or an empty
  scope allows nothing (fail closed). Scope and class arguments supplied by the model MUST be
  ignored.
- **FR-007**: The tool list shown to the model for a run MUST contain only tools whose permission
  the run's pinned spec grants in the run's mode. This adds to 008 FR-002, which checks bindings
  when the catalogue is registered.

**SharePoint backend**

- **FR-008**: The SharePoint backend MUST sign in as an application with a certificate, with no
  user. It MUST rely on a permission that, on its own, reaches no site, with read access granted
  by an administrator per site (or per library).
- **FR-009**: Logical grounding scope items in specs (e.g. `/strategy`) MUST map to SharePoint
  sites, libraries or folders through operator settings. Site addresses and ids MUST NOT appear
  in specs, catalogues or code (constitution I and XI).
- **FR-010**: Each returned document's data class MUST come from its sensitivity label through an
  operator-maintained label-to-class mapping onto the shared data class catalogue. A document
  with no label, or an unmapped label, MUST NOT be returned.
- **FR-011**: Search MUST return up to the requested number of results (1 to 10, default 5),
  ranked by the source, each limited to one section-level passage with a snippet of at most
  1,000 characters. Read MUST return one section, or the document outline, of at most 8,000
  characters, marked as cut when shortened.
- **FR-012**: Documents MUST be turned into text with headings preserved, so sections can be
  addressed as in feature 008. At minimum this covers Word, PDF, PowerPoint, plain text and
  Markdown files. Other types are skipped.
- **FR-013**: Results MUST keep the feature 008 result shape (source, document, section, title,
  snippet or text, content hash as `sha256:` of the returned text, data class, synthetic flag,
  cut flag). They MUST also carry the document's web link and its version identifier at the time
  of retrieval. Real-source results carry `synthetic = false`.
- **FR-014**: Throttling responses MUST be retried with back-off within the tool's time limit.
  Outages and authentication failures MUST return "source unavailable: <source>" to the agent
  and raise an operational alert, at most once per source per 15 minutes.

**Evidence**

- **FR-015**: Every result returned to an agent MUST be recorded as a retrieval, as in feature
  008, adding the document link and version.
- **FR-016**: The text returned for each retrieval MUST be stored once under its content hash in
  the platform's content store, so the run detail can show it and a citation can be checked
  against it later.
- **FR-017**: Citation checking (008 FR-016), controls, the ledger record and the run detail MUST
  work unchanged with real-source retrievals.

**Configuration and startup**

- **FR-018**: At startup, the orchestrator MUST refuse to start when:
  - a source is set to a real backend without its required settings (tenant, app id,
    certificate, scope mapping, label mapping); or
  - a registered spec's grounding scope item for that source has no mapping.

  It MUST name what is missing.
- **FR-019**: Credentials MUST come from the environment or a vault only, and MUST NOT appear in
  logs, traces, run records or error messages (constitution XI).
- **FR-020**: Every knowledge call MUST emit a span tagged with the run id, source, operation,
  backend and result count, without content (constitution X).

**Unchanged**

- **FR-021**: No change MUST be needed to the T0 spec, the agents catalogue, prompts or playbooks
  to switch T0's SharePoint grounding from synthetic to real.

### Key Entities

- **Source backend setting**: per environment and per source, whether the source is read from the
  local folder or a real system, plus that system's settings.
- **Scope mapping**: an operator setting from a logical grounding scope item (as written in specs)
  to one or more SharePoint locations (site, library, optional folder).
- **Label mapping**: an operator setting from SharePoint sensitivity labels to data class ids in
  the shared data class catalogue.
- **Retrieval** (extends 008): one result returned to an agent. It adds the document web link,
  the document version, and a reference to the stored text by content hash.
- **Stored retrieved text**: the exact text returned to the agent, stored once by content hash.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: For the T0 reference use cases run against the real source, 100% of retrievals come
  from granted sites within T0's grounding scope, and none are above `internal`.
- **SC-002**: In tests, 0 documents that are unlabelled, unmapped, out of scope or above the
  ceiling reach an agent. Each case is refused with a recorded reason.
- **SC-003**: For every citation in a closed run, an auditor can view the text the agent read and
  confirm its hash in under 1 minute, including after the source document has changed.
- **SC-004**: Switching T0 from synthetic to real SharePoint needs only environment settings and
  an admin site grant, with no spec, catalogue, prompt or code change.
- **SC-005**: With only local backends, the full 008 grounding test suite and the T0 to T2
  reference replays pass without the knowledge server running.
- **SC-006**: A misconfigured real source is caught at startup in 100% of the configuration tests,
  with the missing item named.
- **SC-007**: During a simulated SharePoint outage, T0 runs still complete their attempts or ask a
  clarification. No attempt fails only because the source was unavailable.

## Assumptions

- The organisation's strategy and policy documents live in SharePoint Online sites, not in
  SharePoint Embedded containers.
- An administrator can grant the platform's app identity read access per site, and sensitivity
  labels are applied to the documents in scope. Documents without labels are deliberately
  excluded rather than defaulted.
- The agents are not users. Results are not trimmed to any person's own SharePoint permissions,
  which is why access is limited to granted sites, scope and class. On-behalf-of access is out
  of scope.
- The platform's app identity credential sits in the orchestrator process. This trade-off was
  accepted on 2026-12-01: the model cannot run code, only call tools with filtered arguments.
- The search query text is sent to SharePoint inside the organisation's own tenant, so no data
  leaves the tenant.
- Under constitution XII this feature supports no MVP demo moment directly. Unless the CoE pulls
  it in, the plan records it as post-MVP. The local backend part (no knowledge server needed) can
  serve the demo.
- Out of scope:
  - an organisation-wide knowledge gateway for other AI clients;
  - on-behalf-of user access;
  - other real sources (Confluence, portfolio, Jira, architecture repository, MCP registry);
  - renaming the `mcp:` permission prefix;
  - write access to any source.
- Related decisions: the linear gate lifecycle, and feature 008's grounding, citation and
  clarification rules, which stay in force.

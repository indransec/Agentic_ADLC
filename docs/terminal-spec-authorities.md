# Terminal spec authorities: brief summary

As of 2026-11-27. The `authorities` section of a terminal spec (`adlc-specs/terminals/T*.yaml`) says
what each actor in a terminal may do. Today the runtime fence is `tool_scopes`, `data_access`,
`sign_off` and `status_rights`; `allow` is validated at spec time only.

## Attributes

| Attribute | Governs | T0 value |
| --- | --- | --- |
| `allow` / `deny` | Actions on ADLC resources, as `verb:resource` | allow `read:knowledge_base`, `read:usecase_portfolio`, `write:T0.artifacts`; deny `write:any_other_terminal`, `contact:external_parties` |
| `tool_scopes` | MCP tools the agent may call, as `mcp:<server>:<scope>` | `mcp:confluence:read`, `mcp:sharepoint:read`, `mcp:portfolio:read` |
| `data_access.max_class` | Most sensitive data class the run may handle | `internal` |
| `sign_off` | Who must approve before the run passes | 1 `business_owner` |
| `status_rights` | Who may set which status | reviewer `recommend`; human `pass`, `rework`, `exception`, `terminate`; orchestrator `escalate` |

Variants in other terminals: `tool_scopes_by_mode`, `sign_off.by_tier` / `by_mode` / `plus` / `board`
/ `external`, and the `emergency` and `retirement` blocks.

## How a request is checked

Agent tool calls go through `ToolGate.call` (`src/adlc/agents/tools.py`), then
`PolicyEngine.authorize_decision` (`src/adlc/policy/engine.py`), then `authorization.decide`
(`src/adlc/policy/authorization.py`). The permission comes from the tool binding in
`adlc-specs/shared/agents.yaml` (for example `confluence_search → mcp:confluence:read`). Every
decision is recorded as a `PolicyDecision`.

1. The actor `agent:<run_id>` must be bound to this run, otherwise "out of scope".
2. A matching `deny` pattern refuses. Deny always wins.
3. A request starting with `mcp:` must match `tool_scopes` (or `tool_scopes_by_mode` for the run's
   mode). `allow` is never consulted for it.
4. Any other request must match `allow`.
5. Nothing matched: refused (default deny).

Patterns are `fnmatch` globs; a trailing `.all` is rewritten to `.*`.

## `allow` vs `tool_scopes`

The split is by the permission string's prefix, not by how a tool is implemented. A tool bound with
a non-`mcp:` permission (for example a future `write:repo.feature_branch`) would be governed by `allow`.

| | `tool_scopes` | `allow` |
| --- | --- | --- |
| Protects | Calls to external systems through MCP servers | Actions inside the ADLC: ledger, artifacts, repos, pipelines, events, registry |
| Format | `mcp:<server>:<scope>` | `<verb>:<resource>` |
| Catalogue | `adlc-specs/shared/mcp_servers.yaml` | `adlc-specs/shared/permissions.yaml` (verbs, duty groups) |
| Enforced at runtime | Yes: limits the tools offered to the agent and checks every call | No: nothing builds a non-`mcp:` request yet |
| Spec rules | V-30, cross-spec scope checks | V-07, V-12, V-16 (separation of duties) |

## Enforcement today

| Attribute | Runtime | Where |
| --- | --- | --- |
| `tool_scopes`, `tool_scopes_by_mode` | Yes | `authorization.decide`; tool listing in `agents/mcp_tools.py` |
| `deny` | Only against `mcp:` tool calls | `authorization.decide` |
| `allow` | No (spec-time only) | V-07, V-12, V-16 |
| `data_access.max_class` | Yes | Run ceiling via `resolve_ceiling` (`agents/context.py`); model approval (`agents/catalogue.py`); sent on every gateway call; resolvers fail closed |
| `sign_off` | Yes | `spec_view.sign_off_rule()`, enforced by the orchestration engine; role-based, any holder of the role can approve |
| `status_rights` | Yes | Decision form outcomes (`inbox/forms.py`); `raise_event` check (`orchestration/service.py`); reviewer and orchestrator rights are fixed by the code |

Artifacts are written by the orchestrator under the run's own ledger key, so an agent cannot write
into another terminal. That comes from the design, not from `allow`.

## Known gaps

- `allow` is not enforced at runtime. Making it count needs enforcement points that build requests:
  artifact writes (`write:<terminal>.artifacts`), evidence reads (`read:ledger.<T>`), event proposals
  (`raise:lifecycle_event`), and future non-MCP tools.
- Ranges such as `read:ledger.T0-T2` are not globs and would never match `read:ledger.T1`. They need
  expanding when the spec is loaded.
- Abstract denies such as `write:any_other_terminal` match only that literal text. They need expanding
  into concrete patterns, or a spec rule that flags deny entries that can never match.
- There is no resource catalogue, so a typo in `allow` is not caught at validation.
- `allow` and `tool_scopes` overlap: `read:usecase_portfolio` duplicates `mcp:portfolio:read`, and
  `read:knowledge_base` duplicates the knowledge tool scopes. Only the `mcp:` entry is checked.

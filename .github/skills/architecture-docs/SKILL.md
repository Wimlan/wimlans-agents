---
name: architecture-docs
description: Document and update software architecture in docs/architecture. Covers system overview, components, data flow, dependencies, deployment, and Architecture Decision Records (ADRs). Use when architecture is created, changed, or reviewed.
---

# Architecture Documentation

## When to use

- Asked to document, explain, or update the architecture.
- A change adds, removes, or moves a component, service, module boundary, data store, or external integration.
- A design decision was made that future contributors need to understand.

## Target structure

Keep architecture documentation in the repository, versioned with the code.
Follow the existing documentation layout and create only what the project needs.
For new architecture documentation, use:

```
docs/architecture/
  README.md          # index and reading order
  overview.md        # system context and purpose, one diagram
  components.md      # modules/services, responsibilities, owners of each boundary
  data-flow.md       # how data moves, key sequences, storage
  dependencies.md    # external services, libraries that shape the design, versions
  deployment.md      # runtime environments and how components are run (if applicable)
  decisions/
    ADR-0001-short-title.md
```

## Workflow

1. **Discover.** Read the entry points, top-level folder layout, build/config files
   (for example `package.json`, `pyproject.toml`, `Dockerfile`, CI config), and any existing
   `docs/architecture` content. Use search to find imports, routes, and integration clients.
2. **Map.** List components with one-line responsibilities. Note which component owns each
   piece of state and which components call which.
3. **Compare.** Check the map against existing docs. Note each mismatch.
4. **Write.** For a review-only request, report mismatches without editing files.
   Otherwise, update the affected files only. Keep each component entry to a few lines:
   purpose, key paths, inbound and outbound dependencies.
5. **Diagram.** Add or update a Mermaid diagram in `overview.md` and, when useful, in `data-flow.md`.
6. **Record decisions.** When a change reflects a deliberate choice (framework, storage,
   protocol, split of a service), create an ADR. Do not record decisions that you only inferred.
7. **Report.** List the files changed, anything marked `TODO(verify)`, and any drift between
   code and the previous docs.

## Mermaid templates

Component view:

```mermaid
flowchart LR
  Client[Client app] --> API[API service]
  API --> Svc[Domain service]
  Svc --> DB[(Database)]
  Svc --> Ext[External provider]
```

Sequence view:

```mermaid
sequenceDiagram
  participant U as User
  participant A as API
  participant S as Service
  U->>A: POST /orders
  A->>S: createOrder(dto)
  S-->>A: order id
  A-->>U: 201 Created
```

## ADR format

File: `docs/architecture/decisions/ADR-NNNN-short-title.md`. Number sequentially; never renumber.

```markdown
# ADR-NNNN: Title

- Status: Proposed | Accepted | Superseded by ADR-XXXX
- Date: YYYY-MM-DD

## Context
What forces led to this decision.

## Decision
What was decided, stated plainly.

## Consequences
Trade-offs, follow-up work, and what becomes harder.
```

## Quality checklist

- Every component named in the docs exists in the code.
- Every diagram matches the text next to it.
- No secrets, credentials, or internal hostnames.
- Unverified statements are marked `TODO(verify)`.
- Links between files resolve.

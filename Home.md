# 8gentjr in the 8GI ecosystem

> 8gent Jr: a personalised AI OS and communication companion for neurodivergent children. Free forever. Public, Apache-2.0.

**For:** Neurodivergent children, their parents and therapists.

| | |
|---|---|
| Family | **product**: Things a person installs or opens and uses. The surface the mission is judged on. |
| Status | **active** |
| Domains | [8gentjr.com](https://8gentjr.com) |
| Through-lines | `tl:self-evolving` Gets better every session; `tl:curb-cut` Designed for the disabled first, which builds the better system for everyone; `tl:adopted` Escapes n=1 |
| ISI series | chapter 7 |

## Why this is its own repository

Child data carries its own legal regime (COPPA, GDPR, the DPIA) and 8GO holds a veto on releases, so the checker cannot also own the build. It must be auditable on its own, with nothing adult-facing in the tree.

## Depends on

- `8gi-governance` (Foundation, private), docs: code cites the interim DPIA in docs/legal; AGENTS.md ecosystem section is written by governance CI

## Consumed by

- `8gent` (Foundation, private), docs: superseded by it for 8gent Jr

## Roadmap

Epics are GitHub issues labelled `epic` plus one of `P0` `P1` `P2` `P3`. Live view: [Roadmap wiki page](https://github.com/8gi-foundation/8gentjr/wiki/Roadmap), [open epics](https://github.com/8gi-foundation/8gentjr/issues?q=is%3Aissue+is%3Aopen+label%3Aepic).
Project board: https://github.com/orgs/8gi-foundation/projects/2.

## Neighbourhood

```mermaid
graph LR
  r_8gentjr["8gentjr"]
  r_8gi_governance["8gi-governance"]
  r_8gent["8gent"]
  r_8gentjr -.-> r_8gi_governance
  r_8gent -.-> r_8gentjr
  style r_8gentjr stroke-width:3px
```

Solid arrows are runtime, build, deploy, contract, install or template couplings. Dashed arrows are documentation or planned links.

This page is generated from the 8GI Foundation's ecosystem manifest (updated 2026-09-01). Wiki: [8gentjr](https://github.com/8gi-foundation/8gentjr/wiki).

| Live on GitHub | |
|---|---|
| Visibility | public |
| Licence on GitHub | Apache-2.0 |
| Default branch | main |
| Last push | 2026-08-29 |
| Open issues / PRs | 77 / 16 |
| Open epics | 5 |

_Rendered 2026-09-01._

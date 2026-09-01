# 8gentjr in the 8GI ecosystem

> 8gent Jr: a personalised AI OS and communication companion for neurodivergent children. Free forever. Public, Apache-2.0.

| | |
|---|---|
| Family | **product**: Things a person installs or opens and uses. The surface the mission is judged on. |
| Status | **active**. Commits through 2026-08-29; 93 open issues; multi-sensory learning wave shipped in PR 227. |
| Owner | 8GO Solomon (escalation: 8PO, 8DO, 8SO) |
| Domains | [8gentjr.com](https://8gentjr.com) |
| Through-lines | `tl:sovereign` Runs on the person's own machines, owns its memory, depends on no vendor; `tl:self-evolving` Gets better every session; `tl:curb-cut` Designed for the disabled first, which builds the better system for everyone; `tl:adopted` Escapes n=1 |
| ISI series | chapter 7 |
| Visibility | unknown (intent: public) |
| Licence | unknown (intent: Apache-2.0) |
| Default branch | unknown |
| Last push | unknown |
| Open issues / PRs | unknown |
| Canonical checkout | `~/8gentjr` |

## Why this is its own repository

Child data carries its own legal regime (COPPA, GDPR, the DPIA) and 8GO holds a veto on releases. It must be auditable on its own, with nothing adult-facing in the tree.

## Depends on

- [8gi-governance](https://github.com/8gi-foundation/8gi-governance): code cites the interim DPIA in docs/legal; AGENTS.md ecosystem section is written by governance CI ([wiki](https://github.com/8gi-foundation/8gi-governance/wiki))

## Consumed by

- [8gent](https://github.com/8gi-foundation/8gent): superseded by it for 8gent Jr ([wiki](https://github.com/8gi-foundation/8gent/wiki))

## Roadmap

Epics are GitHub issues labelled `epic` plus one of `P0` `P1` `P2` `P3`. Live view: [Roadmap wiki page](https://github.com/8gi-foundation/8gentjr/wiki/Roadmap), [open epics](https://github.com/8gi-foundation/8gentjr/issues?q=is%3Aissue+is%3Aopen+label%3Aepic).
Project board: https://github.com/orgs/8gi-foundation/projects/2.

## Neighbourhood

```mermaid
graph LR
  r_8gentjr["8gentjr"]
  r_8gi_governance["8gi-governance"]
  r_8gent["8gent"]
  r_8gentjr --> r_8gi_governance
  r_8gent --> r_8gentjr
  style r_8gentjr stroke-width:3px
```

Full map: [8GI Org Atlas](https://github.com/8gi-foundation/8gi-governance/blob/main/docs/8GI-ORG-ATLAS.md) and the [ecosystem hub wiki](https://github.com/8gi-foundation/8gi-governance/wiki). Rendered 2026-09-01.

# Unified Commerce Management Platform

> A proposed centralised workspace for businesses managing commerce
> operations across multiple online marketplaces.

**Project status:** Discovery and requirements definition  
**Documentation baseline:** v0.1  
**Implementation status:** Not started / not confirmed

## Overview

The project explores a unified commerce management platform inspired by
the operational capabilities of products such as Unicommerce.

The broad product direction is to help a business manage
marketplace-related operations from one place rather than working
independently in several marketplace dashboards.

Potential areas include:

- Central product catalogue
- Marketplace-specific product listings
- Inventory management
- Consolidated order management
- Synchronisation and integration monitoring
- Basic business reporting

These are areas under investigation, not a statement that the features
have been implemented or fully approved.

## Problem hypothesis

Businesses that sell through multiple online marketplaces may face
fragmented workflows for maintaining product information, stock, orders,
returns and operational reporting.

The project will investigate whether a centralised workspace can reduce
this operational friction for a clearly defined initial customer
segment.

This problem hypothesis has not yet been validated through customer
interviews.

## Current confirmed direction

- Build a unified commerce management platform.
- The platform is intended for businesses selling through multiple
  online marketplaces.
- The project should be developed incrementally, beginning with a
  realistic V1.
- The project is being approached as an individual-developer project
  with an initial one-month development target and limited hosting
  budget.

## Not yet decided

- Initial target customer segment
- First marketplace to support
- Whether V1 uses simulated integrations, one live integration, or a
  hybrid
- Primary V1 workflow
- Technology stack
- Inventory allocation model
- Hosting provider and budget ceiling
- Whether real businesses will be onboarded during the first release

See [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md),
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), and
[docs/DECISIONS.md](docs/DECISIONS.md).

## Proposed architecture direction

A modular monolith has been proposed for V1: one backend application
organised into clear business modules, one frontend application, and one
primary relational database. Marketplace integrations should be isolated
behind adapters. Background processing may be used for synchronisation.

This is an architectural proposal, not an approved implementation
decision. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Repository documentation

| Document                 | Purpose                                                     |
|--------------------------|-------------------------------------------------------------|
| `AI_CONTEXT.md`          | Concise project context for AI assistants                   |
| `AGENTS.md`              | Instructions and boundaries for coding agents               |
| `docs/REQUIREMENTS.md`   | Product requirements, priorities and open questions         |
| `docs/ARCHITECTURE.md`   | Proposed system structure and data model                    |
| `docs/TECH_STACK.md`     | Technology investigation status and decision criteria       |
| `docs/BEST_PRACTICES.md` | Engineering principles to follow once implementation begins |
| `docs/DECISIONS.md`      | Confirmed decisions, proposals and unresolved decisions     |
| `docs/ROADMAP.md`        | Staged delivery plan                                        |
| `docs/PROGRESS.md`       | Current project status and work log                         |

## Development

No application implementation or technology stack has been selected yet.
Do not assume that commands, dependencies, environment variables or
deployment steps exist.

Before implementation, resolve the open decisions documented in
`docs/DECISIONS.md` and update the requirements and technology
documentation.

## Project principles

1.  Validate the customer problem before expanding scope.
2.  Prefer the simplest architecture that supports validated
    requirements.
3.  Keep marketplace-specific behaviour behind integration boundaries.
4.  Treat inventory and order correctness as critical.
5.  Protect business data and marketplace credentials.
6.  Document decisions and trade-offs.
7.  Do not claim functionality is complete without evidence.

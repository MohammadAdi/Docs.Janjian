# Docs.Janjian

Shared documentation repository for the Janjian platform (backend + frontend).

This repo is consumed as a **git submodule** at `docs/` in:
- [`MohammadAdi/Backend.Janjian`](https://github.com/MohammadAdi/Backend.Janjian)
- [`MohammadAdi/Frontend.Janjian`](https://github.com/MohammadAdi/Frontend.Janjian)

Single source of truth for product, requirements, architecture, and sprint docs.

## Structure

| Folder | Owner | Description |
|--------|-------|-------------|
| `discovery/` | Business Analyst | Business vision, problems, goals, market, personas |
| `product/` | Product Owner | Product roadmap, prioritized backlog, release plans |
| `requirements/` | Requirement Engineer | BRD, user stories, acceptance criteria, spec sheets |
| `domain/` | Domain Expert | Domain model, entities, value objects, domain events |
| `architecture/` | Solution Architect | System design, API contracts, ERD, tech stack |
| `sprint/` | Sprint Planner | Sprint plans, backlogs, velocity tracking |
| `engineering/` | Engineers | Backend & frontend implementation notes |
| `standards/` | Architects | Coding standards, review checklists |
| `testing/` | QA | Test plans, test cases, coverage reports |
| `release/` | DevOps | CI/CD, deployment, rollback |
| `project/` | PMO | Baselines, milestones, project inventory |
| `reviews/` | Reviewer | Consistency reports, gap analysis, recovery plans |

## Workflow

```
Edit in this repo
      │
      ▼
git commit + push to main
      │
      ▼
In Backend.Janjian and Frontend.Janjian:
   git submodule update --remote docs
      │
      ▼
Both repos pick up the same docs at the same commit
```

## Contributing

1. Open a PR against `main` in this repo.
2. After merge, downstream repos pull the new commit via submodule update.
3. CI in downstream repos runs the submodule-aware checkout automatically.
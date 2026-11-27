# Pulse

Replace a static resume with a live, verifiable Pulse Score built from what early-career engineers actually do on GitHub and LeetCode, and give recruiters a faster way to find proven builders.

## Problem

India's early-career tech hiring runs on near-identical, unverifiable resumes. Strong candidates from lesser-known colleges get filtered out on pedigree, while recruiters wade through claims they cannot check. Pulse bets on **activity as pedigree**: show what candidates are demonstrably doing, not what they claim.

**Users:** a student with real GitHub and LeetCode work but no brand-name college; a startup recruiter who needs proven coders without reading hundreds of lookalike resumes.

## How it works

```mermaid
flowchart LR
    C[Candidate onboarding] --> I[Connect GitHub OAuth<br/>verify LeetCode]
    I --> S[Pulse Score 0-100]
    S --> P[Public proof profile]
    S --> K[Candidate cockpit<br/>suggestions, prep, copilot]
    J[Recruiter posts JD] --> X[JD parser - Groq]
    X --> M[Match + pipeline]
    P --> M
    M --> R[Recruiter discover,<br/>search, requests]
```

**Pulse Score (0 to 100)** in `apps/candidate-service/src/lib/candidate-cockpit.ts`:

| Component | Max | Signals |
| --- | --- | --- |
| GitHub velocity | 25 | Commits in 90 days, stars, languages, README coverage |
| Problem solving | 25 | Weighted LeetCode solves, contest rating |
| Profile completeness | 20 | Required profile fields filled |
| Consistency | 15 | Current streak, recent commits and activity |
| Engagement | 15 | Mock interviews, accepted suggestions, recent activity |

Every component is capped, so no single signal can dominate the score.

## What is in the repo

- **Candidate app:** onboarding, dashboard, proof page, opportunities, apply, inbox, prep, streak and an AI copilot.
- **Recruiter app:** dashboard, discover, search and candidate requests.
- **Services:** auth, candidate, pipeline and notification services (Node, TypeScript), plus JD-parser and copilot services (Python, FastAPI, Groq).
- **Data:** Supabase Postgres migrations and storage setup; Docker Compose with an Nginx gateway for local orchestration.

## Tech stack

Next.js, TypeScript, Tailwind CSS · Node/Express microservices · Python FastAPI · Groq · Supabase (Postgres, Auth, Storage) · Turborepo · Docker Compose, Nginx

## Run locally

```bash
npm install
cp apps/web/.env.local.example apps/web/.env.local     # Supabase, GitHub OAuth, LeetCode API URL
cp infrastructure/.env.example infrastructure/.env     # service URLs, Groq key, JWT secret
npm run dev                                            # Turborepo runs the workspaces
```

Or run the whole stack in containers: `docker compose -f infrastructure/docker-compose.yml up`.

Database: apply `supabase/migrations/` then `infrastructure/migrations/` in order.

## Product notes

- Scores come from verifiable sources through OAuth or public profiles, not self-reported skills.
- Caps per component are a first anti-gaming measure; time decay and anomaly checks are the next layer.
- Privacy controls decide what appears on the public profile.

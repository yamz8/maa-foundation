### MAA Foundation

The MAA Foundation is a practical playbook and reference for building agent‑native organizations — where humans and autonomous/AI agents operate together with safety, measurability, and clear ownership. This site hosts the documentation, checklists, and patterns referenced in “From MBA to MAA: Structuring an Agent‑Native Company.”

This work is inspired by and adapted from the blog post published on [yamz8.com](https://www.yamz8.com/):

- [From MBA to MAA: Structuring an Agent‑Native Company](https://www.yamz8.com/blog/from-mba-to-maa-structuring-an-agent-native-company)

### What is MAA?

- **Focus**: Make agents first‑class colleagues with identity, scope, and owners.
- **Product mindset**: Treat prompts, tools, and policies as versioned product.
- **Safety by default**: Guardrails, observability, and provenance built‑in.
- **Outcome‑oriented**: Optimize cycle time, quality, cost, and trust.

### Why now

Agents can already execute bounded workflows (support triage, data QA, marketing ops, basic engineering chores). The bottleneck is organizational design — ownership, guardrails, and measurement — not raw capability.

### Roles (minimal RACI)

- **Agent Product Manager (APM)**: Problem, KPIs, data contracts, rollout
- **Agent Reliability Engineer (ARE)**: Build, test, deploy; runtime, tracing, SLOs
- **Policy & Safety Lead (PSL)**: Safeguards, incident review, approvals
- **Data Steward (DS)**: Data quality, access, retention, lineage
- **Domain Sponsor**: Scope, budgets, outcomes

### Architecture: Four Layers

1. **Intent & Policy**: goals, constraints, compliance, approvals
2. **Planning & Reasoning**: decomposition, tool selection, memory, critique
3. **Action & Tools**: connectors, functions, RAG, transactions
4. **Observability & Control**: tracing, metrics, cost, drift, human‑in‑the‑loop

### Lifecycle

1. Define the job (boundaries, success metrics, failure modes)
2. Simulate (replay real data, adversarial prompts, policy edge cases)
3. Pilot (staged envs, kill‑switches, feedback loops)
4. Operate (SLOs, on‑call, budgets, continuous eval, drift alerts)
5. Improve (post‑incident reviews, dataset curation, tool hardening)

### Guardrails & Governance

- **Identity**: stable IDs, signed actions, audit trails
- **Authorization**: least‑privilege, time‑boxed scopes, JIT elevation
- **Policy**: allow/deny lists, redaction, content/action policies
- **Approvals**: human checkpoints for irreversible/costly ops
- **Provenance**: attach intent, inputs, model/tool versions to every action

### Capability Map

| Layer            | Capabilities                           | Primary Owner |
| ---------------- | --------------------------------------- | ------------- |
| Intent & Policy  | Goals, constraints, approvals           | APM / PSL     |
| Planning         | Decomposition, tool choice, memory      | ARE           |
| Action & Tools   | Connectors, RAG, transactions           | ARE           |
| Observability    | Tracing, evals, cost, drift             | ARE           |
| Governance       | Identity, authZ, provenance             | PSL           |

### Getting started (docs site)

This repository is a Next.js site (Fumadocs) that hosts the MAA documentation.

```bash
npm run dev
# or
pnpm dev
# or
yarn dev
```

Then open `http://localhost:3000`.

### Project structure highlights

- `app/(home)`: Landing and other pages
- `app/docs`: Documentation layout and pages
- `app/api/search/route.ts`: Search API route handler
- `lib/source.ts`: Content source adapter, see `loader()` API
- `lib/layout.shared.tsx`: Shared options for layouts

### Contributing

- **Issues & ideas**: Open an issue in `yamz8/maa-foundation`.
- **Content**: Propose changes to docs under `content/docs`.

### Related reading

- [From MBA to MAA: Structuring an Agent‑Native Company](https://www.yamz8.com/blog/from-mba-to-maa-structuring-an-agent-native-company)
- [yamz8.com — Blog and portfolio](https://www.yamz8.com/)

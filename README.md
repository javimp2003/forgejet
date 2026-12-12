# ForgeJet

<p align="center">
  <img src="assets/forgejet-logo.png" alt="ForgeJet logo" width="180" />
</p>

> **The open, vendor-neutral foundation for building your own Agentic Software Factory.**
>
> Connect the tools you already use. Govern how agents work. Turn engineering intent into reviewable, evidence-backed change.

<!-- Project is design-only today. Do not replace these with passing build badges until the project has executable code and CI. -->
![Project status](https://img.shields.io/badge/status-design%20phase-blue)
![License](https://img.shields.io/badge/license-Apache--2.0-green)

**ForgeJet is an open-source project in its design phase.** This repository currently contains the product and architecture proposal; it does not yet contain an installable platform or production integrations.

<p align="center">
  <img src="assets/forgejet-overview.png" alt="ForgeJet conceptual architecture: vendor-neutral work intake, engineering systems, agents and AI flow through a self-hosted control plane for orchestration, policy, connectors, execution, audit, approvals, budgets and observability, producing isolated execution, independent verification, reviewable delivery, and feedback." width="100%" />
</p>

[Why ForgeJet](#why-forgejet) · [How it works](#how-it-works) · [Architecture](#architecture-at-a-glance) · [Design principles](#design-principles) · [Roadmap](#roadmap) · [Full platform specification](docs/PLATFORM_SPEC.md)

---

## The idea

An engineering organization may use Jira, Linear, or Azure DevOps for work; GitHub, GitLab, or Bitbucket for source; Claude Code, Codex, OpenHands, or another coding runtime; and a separate CI/CD, model gateway, identity provider, and cloud. ForgeJet is intended to coordinate those systems as one **self-hosted, governed software production capability**.

It should let a team assemble this lifecycle without adopting one prescribed vendor stack:

```mermaid
flowchart LR
    I[Engineering intent<br/>ticket · incident · request · API] --> C[Factory control plane<br/>normalize · plan · policy · queue]
    C --> X[Isolated execution<br/>agent runtime · tools · workspace]
    X --> E[Evidence package<br/>diff · checks · provenance · trace]
    E --> R[SCM review surface<br/>branch · PR / MR]
    R --> G{Repository and release gates}
    G -->|approved| D[Existing CI/CD and deployment]
    G -->|changes requested| C
    D --> F[Operational feedback<br/>telemetry · incident · outcome]
    F -. new, governed work .-> C
```

The system coordinates work and preserves evidence; it does **not** make a model the authority for product decisions, security policy, merge approval, or production access.

## Why ForgeJet

Most organizations already have systems of record and delivery pipelines. Replacing them with a single proprietary stack creates a new dependency and a difficult migration. Wiring each new agent to every ticket tracker, repository host, model endpoint, runner, identity provider, and observability backend creates a fragile web of point-to-point integrations.

ForgeJet proposes a third path: a small, explicit core with replaceable adapters and published contracts. The organization chooses its systems; the factory coordinates work across them.

| The organization chooses | ForgeJet supplies |
|---|---|
| Work tracker and intake channels | A normalized work-item lifecycle and connector contract |
| Coding agent, model, and AI gateway | Runtime and inference interfaces, policy enforcement points, and run limits |
| Git hosting and review process | A change-proposal lifecycle that preserves the host's review and branch protections |
| CI/CD, runners, and deployment targets | Dispatch, evidence collection, release gates, and separation of duties |
| Cloud, Kubernetes, or local infrastructure | Deployment profiles and execution-provider contracts |
| Identity, secrets, policy, and observability products | Integration points and auditable security boundaries |

**Provider-neutral does not mean every product has identical behavior.** Adapters must publish what they support, report capability gaps, and fail clearly when a requested action cannot be honored. The core must not silently pretend that a provider-specific capability exists everywhere.

## How it works

1. **Receive intent.** A signed webhook, API, portal request, incident, or operator action creates a correlated factory task.
2. **Normalize and check.** The intake adapter verifies the source, deduplicates delivery, resolves repository and policy context, and rejects work outside the configured scope.
3. **Plan within limits.** A planner can clarify requirements, collect context, identify acceptance criteria, and propose a plan. Deterministic policy decides whether the plan may proceed or needs a person.
4. **Run in an isolated workspace.** A selected agent runtime works against a bounded repository snapshot with short-lived identity and an explicit tool allowlist. It does not receive production credentials.
5. **Verify independently.** Existing CI and configured checks run in a separate execution context. The factory records results and links them to the task, commit, and run.
6. **Propose a change.** A source-control adapter creates or updates a branch and draft PR/MR using a narrowly scoped identity. The factory never self-approves or bypasses repository protections.
7. **Human or policy gate.** Review, risk thresholds, required checks, and protected-environment approvals control merge and deployment according to organization policy.
8. **Learn from the outcome.** CI failures, review feedback, deployment results, and operational signals are attached to the task. They may inform a later run; they do not automatically grant broader authority.

Every task should have a durable ID, a state-transition history, a cancellation path, bounded retries, a cost/time budget, and a final outcome such as `completed`, `needs_input`, `rejected`, `failed`, or `cancelled`.

## Architecture at a glance

```mermaid
flowchart TB
    subgraph Systems[Organization systems — selected by each deployment]
      Tracker[Work tracker / intake]
      SCM[Git host / PRs]
      Runtime[Agent runtime]
      AI[Model endpoint / AI gateway]
      CI[CI and CD]
      Identity[Identity and secret systems]
      Ops[Observability and incident systems]
    end

    subgraph ForgeJetPlane[ForgeJet — self-hosted control plane]
      Edge[Ingress and API]
      Orchestrator[Durable task orchestrator]
      Policy[Policy and approval service]
      Registry[Connector and capability registry]
      Evidence[Evidence and audit ledger]
      Telemetry[OpenTelemetry instrumentation]
      Edge --> Orchestrator
      Orchestrator <--> Policy
      Orchestrator <--> Registry
      Orchestrator --> Evidence
      Orchestrator --> Telemetry
    end

    subgraph Execution[Customer-controlled execution plane]
      Broker[Identity / tool broker]
      Sandbox[Ephemeral isolated workspace]
      Checks[Independent checks / CI runners]
      Broker --> Sandbox
      Sandbox --> Checks
    end

    Tracker <--> Edge
    Orchestrator <--> SCM
    Orchestrator <--> Runtime
    Runtime <--> AI
    Policy <--> Identity
    Orchestrator <--> CI
    Ops --> Evidence
    Orchestrator --> Broker
    Sandbox --> SCM
```

The diagram is a target design, not an implementation claim. The full component model, trust boundaries, adapter contracts, task state machine, and deployment options are in the [platform specification](docs/PLATFORM_SPEC.md).

### Interoperability strategy

Use open protocols where they fit, while retaining explicit domain contracts where no shared protocol covers the behavior:

- **MCP** can expose tools and context to compatible agent hosts; it does not replace authorization, tool policy, or the factory's task lifecycle.
- **A2A** can connect independent agent systems; it does not replace work tracking, execution isolation, or human review.
- **CloudEvents** can provide a common envelope for asynchronous events; the factory still needs event semantics, idempotency, ordering rules, and durable state.
- **OpenTelemetry** can standardize traces, metrics, and logs; sensitive prompt, tool, source-code, and user data must be controlled separately.
- **HTTP APIs and webhooks** remain supported through versioned connector contracts for systems without those protocols.

Standards are integration options, not mandatory dependencies. See [Standards and references](docs/PLATFORM_SPEC.md#standards-and-protocols).

## Design principles

- **Bring your own stack.** No required tracker, SCM, cloud, model, gateway, framework, or CI product.
- **Contracts before connectors.** Define capability, error, identity, pagination, rate-limit, and lifecycle semantics before adding a vendor adapter.
- **Self-hosted and customer-controlled.** Source, prompts, evidence, credentials, and runtime placement remain under the organization's deployment and retention policies.
- **Secure by construction.** Isolate untrusted execution, mediate credentials, apply least privilege, default to deny, and preserve a human-controlled approval path.
- **Evidence over claims.** Store verifiable artifacts and check results, not just agent summaries.
- **Deterministic control around probabilistic work.** Agents can propose and execute bounded tasks; code enforces state transitions, budgets, policy, retries, and release gates.
- **Incremental adoption.** Start in observe-only or propose-only mode; enable execution by repository, task type, and risk tier.
- **Replaceable execution.** Swap agent runtime, model gateway, runner, and deployment provider without rewriting the task domain.
- **Honest capability negotiation.** Surface unsupported actions and partial behavior instead of hiding them behind a lowest-common-denominator abstraction.

## What this project is — and is not

**ForgeJet is intended to be** an integration and governance layer for enterprise agentic engineering: a self-hostable control plane, execution contracts, connector SDK, policy/evidence model, deployment patterns, and an operator experience.

**It is not intended to be** a new issue tracker, Git host, source code review system, model, universal AI gateway, coding agent, CI engine, Kubernetes distribution, or autonomous production deployer. It should integrate with those products and leave their responsibilities intact.

The proposal includes a reference implementation eventually, but avoids requiring one deployment topology. A small single-node profile should be possible for evaluation; production profiles may use managed databases, durable queues, isolated runners, and Kubernetes where appropriate.

## Project status

**Design phase.** This repository contains the project proposal and platform specification only. No CLI, server, installer, adapter, security control, or production-ready feature is available yet. Roadmap items are goals, not shipped capabilities.

| Stage | Intended outcome | Status |
|---|---|---|
| 0 · Foundation | Define scope, terms, architecture, threat model, and community process | In progress |
| 1 · Contracts | Publish domain model, API/event contracts, adapter SDK, and compatibility policy | Planned |
| 2 · Vertical slice | One tracker → isolated agent run → one SCM draft PR, with evidence and manual approval | Planned |
| 3 · Interoperability | Add independently maintained adapters and capability conformance suites | Planned |
| 4 · Enterprise operation | HA control plane, multi-tenant controls, identity federation, policy-as-code, upgrade/security practices | Planned |

## Roadmap

The first implementation should prove one narrow but complete path and make the seams reusable:

1. Finalize architecture decisions and threat model with community review.
2. Define task, run, evidence, connector, capability, policy-decision, and approval contracts.
3. Build a local development profile with mock providers and a no-side-effect demonstration.
4. Implement one reference intake connector, one agent execution adapter, one source-control adapter, and one independent verifier.
5. Demonstrate a draft PR/MR end-to-end with a human approval gate and complete audit evidence.
6. Add additional providers based on community demand and conformance tests.
7. Publish deployment, upgrade, backup, disaster-recovery, and security operations guides before calling any profile production-ready.

See [PLATFORM_SPEC.md](docs/PLATFORM_SPEC.md) for functional requirements, non-functional requirements, deployment profiles, capability model, and acceptance criteria.

## Getting involved

There is no code to install yet. The most useful early contributions are architecture review, threat-model review, requirements and terminology, provider capability research, deployment feedback, and examples of integration pain from real stacks.

- Read the [platform specification](docs/PLATFORM_SPEC.md).
- Open a Discussion or Issue with a concrete use case, provider, or design question.
- Before implementing a connector, propose its contract and required capabilities.
- Keep proposals vendor-neutral; provider-specific behavior belongs in an adapter or capability extension.

Contribution guidelines, code of conduct, security reporting, governance, and release policy must be added before accepting production code or security-sensitive contributions.

## Name and license

**ForgeJet** combines *forge* (fabricating software) and *jet* (speed): the idea is software fabrication at maximum speed, with governance and evidence built into the process. The project is not affiliated with any commercial factory product. Trademark clearance has not been performed.

The repository is licensed under **Apache-2.0**, which permits commercial adoption and includes an explicit patent grant. Project governance and contribution terms should be established before the first code contribution.

## References

- [Model Context Protocol specification](https://modelcontextprotocol.io/specification/2025-11-25) — standard interface for AI hosts, tools, and context.
- [Agent2Agent (A2A) protocol specification](https://a2a-protocol.org/latest/specification/) — interoperability between independent agent systems.
- [CloudEvents specification](https://github.com/cloudevents/spec) — common event envelopes across systems.
- [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/) — useful telemetry vocabulary; conventions are evolving and some fields may contain sensitive data.
- [OpenFeature provider specification](https://openfeature.dev/specification/sections/providers/) — an example of a provider interface that decouples a core API from vendors.

---

<sub>ForgeJet is community-driven design work. Product names and logos mentioned in the proposal belong to their respective owners.</sub>

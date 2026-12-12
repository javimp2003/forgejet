# Factory Fabric — Platform and Product Specification

**Document status:** Proposed design · 0.1  
**Project status:** Design-only; there is no executable implementation yet  
**Purpose:** Define the product boundary, architecture, behavior, security posture, and an implementation path for an open, provider-neutral Agentic Software Factory.

---

## 1. Executive summary

Factory Fabric is a proposed self-hostable platform for composing, operating, and governing an Agentic Software Factory (ASF). It connects an organization's existing work intake, context sources, coding-agent runtimes, AI gateways, source-control systems, verification pipelines, deployment platforms, identity systems, and observability tools through explicit contracts and replaceable adapters.

The platform's job is to make the delivery process **durable, observable, configurable, and governable**. It owns task lifecycle and correlation, policy checkpoints, execution dispatch, evidence collection, and adapter capability discovery. It does not own the underlying source of truth for tickets, code review, CI, models, identity, or production deployment.

The central interaction is:

> **Intent → normalized task → policy-bounded plan → isolated agent execution → independent verification → reviewable change proposal → approved delivery → measured outcome.**

The primary output is not “AI wrote code.” It is a change proposal with a traceable chain of evidence: task identity, approved scope, plan version, agent/runtime identity, repository and commit references, tool actions, checks, review state, and any deployment outcome.

### Product thesis

An enterprise should be able to replace any one provider without rebuilding its factory. That requires more than a collection of connectors. It requires stable domain contracts, an honest capability model, durable orchestration, explicit trust boundaries, portable evidence, tested compatibility, and a deployment model that keeps the organization in control of code and credentials.

### The name

**Factory Fabric** is the proposed public name. A fabric is a shared structure made from distinct threads; the metaphor fits a system that connects separate products without requiring them to become one product. Treat it as a working name until trademark and repository-name review is complete.

---

## 2. Problem statement

Organizations often have a useful set of engineering systems already in place, but agentic work introduces new coordination problems:

1. A task may originate in a tracker, IDE, incident system, portal, API, or schedule.
2. Agent frameworks and coding CLIs have different invocation, file access, and result semantics.
3. AI gateways expose different authentication, model, tool, quota, and audit capabilities.
4. Source-control providers use different APIs and names for branches, pull requests, merge requests, reviews, and checks.
5. CI runners and deploy systems have privileges that must not be inherited by arbitrary agent code.
6. Webhooks are at-least-once, networks fail, workers restart, providers rate-limit, and long-running agent runs can be cancelled or resumed.
7. A generated patch is not evidence that the task is correct, safe, approved, or deployed.
8. Organizations need a way to control autonomy by repository, task class, environment, user, risk tier, and time.
9. Operational results should inform future engineering work without turning production telemetry into unrestricted agent instructions.

Point-to-point integrations multiply maintenance work. A system that hardcodes one tracker, one coding agent, one AI gateway, one Git host, or one Kubernetes distribution recreates the lock-in it was meant to avoid.

---

## 3. Goals, non-goals, and product boundary

### 3.1 Goals

Factory Fabric should:

- Provide a stable, documented, versioned domain model for tasks, runs, plans, approvals, changes, evidence, and outcomes.
- Connect independently selected providers through replaceable adapters and published capability contracts.
- Orchestrate long-running work durably, including retries, cancellation, timeout, deduplication, recovery, and compensation where safe.
- Support synchronous APIs and asynchronous event-driven workflows.
- Keep agent execution in an isolated, bounded, customer-controlled workspace.
- Separate control-plane identity from task execution identity and production deployment identity.
- Enforce policy in deterministic components outside the model.
- Ensure generated changes become draft PRs/MRs or equivalent review objects by default.
- Require independent verification and retain evidence linking request → plan → run → commit → checks → review → release.
- Provide a local or small-team evaluation profile plus scalable self-hosted deployment options.
- Offer a connector SDK, conformance tests, provider examples, and compatibility policy so the community can extend the system.
- Make provider and model choice measurable without treating token counts or raw PR counts as delivery quality.

### 3.2 Non-goals

The platform will not attempt to:

- Replace issue trackers, Git hosting, review interfaces, CI engines, registries, cloud control planes, or observability backends.
- Build or bundle a proprietary model or insist on one model-provider API.
- Define one universal coding-agent prompt, framework, or workflow for all teams.
- Claim that MCP, A2A, an OpenAI-compatible API, or any other protocol makes two provider products behaviorally identical.
- Treat LLM output as proof, approval, or policy.
- Grant agents merge rights or production credentials by default.
- Guarantee secure isolation merely because tasks use containers, pods, worktrees, namespaces, or separate processes. Isolation strength depends on the selected runtime and its configuration.
- Require Kubernetes for the smallest deployment profile.
- Promise that all features are available in all adapters; providers expose capabilities and limitations explicitly.
- Auto-learn policy from model behavior or silently expand permissions based on successful past runs.

### 3.3 Product boundary

| Responsibility | Owned by Factory Fabric | Remains with external system |
|---|---|---|
| Work | Normalized task ID, correlation, factory lifecycle | Ticket or incident as authoritative business record |
| Planning | Plan artifact, policy checkpoint, acceptance mapping | Product requirements and human ownership |
| Agent run | Dispatch, bounded execution contract, lifecycle, evidence references | Model reasoning and coding runtime internals |
| Code | Workspace identity, branch proposal lifecycle, link to diff | Git object model, repository ACLs, source of truth |
| Verification | Check orchestration contract and evidence correlation | Actual build/test/security tool behavior and results |
| Release | Approval linkage and dispatch request | Repository/environment protections and deployment system |
| Identity | Task-scoped identity context and authorization intent | IdP, credential issuance, workload identity implementation |
| AI access | Routing interface and policy decision points | Model, gateway, guardrail, and provider execution |
| Telemetry | Correlation model and instrumentation | Metrics/traces/log storage, retention, SIEM, alerting |

---

## 4. Users and primary use cases

### 4.1 Personas

- **Developer:** delegates a bounded change, sees state and evidence, gives review feedback, and retains normal Git workflows.
- **Platform engineer:** installs the factory, configures providers, defines deployment profiles, and keeps the platform reliable.
- **Security engineer:** defines trust boundaries, tool restrictions, identity, data retention, approval rules, and incident response.
- **Engineering manager / product owner:** selects tasks eligible for automation, sets risk tolerance, and measures accepted outcomes.
- **Repository maintainer:** decides where tasks may run and which checks, reviewers, and release rules apply.
- **Connector maintainer:** implements and supports one provider adapter against a public contract.
- **Auditor / incident responder:** reconstructs who or what did an action, under which policy and identity, and with what evidence.

### 4.2 Use cases

1. Turn a tracker issue into a draft pull request, then wait for a human review.
2. Let a developer request a code change from a portal or CLI without changing the existing issue tracker.
3. Ask a read-only operations agent to investigate an alert and attach findings to an incident.
4. Run continuous AI maintenance tasks such as dependency-update triage, documentation proposals, or test-gap analysis.
5. Use different agents and model routes for planning, implementation, review assistance, and summarization.
6. Route work to a self-hosted model gateway for one repository and a cloud provider for another, subject to policy.
7. Run a verifier in a different identity and workspace from the coding agent.
8. Pause, cancel, or resume a long-running task after a worker crash without duplicating external writes.
9. Export an evidence bundle for audit without exporting prompts or sensitive source content by default.
10. Replace the issue tracker, Git host, AI gateway, runner provider, or deployment target while keeping the task domain stable.

---

## 5. Conceptual architecture

### 5.1 Planes

1. **Experience plane:** API, CLI, optional UI, webhooks, developer portal, approval inbox, and status surfaces.
2. **Control plane:** intake, normalization, durable workflow, routing, task state, policy evaluation, approvals, scheduling, and budgets.
3. **Integration plane:** adapter registry, connector lifecycle, capability negotiation, provider clients, and event translation.
4. **Agent execution plane:** disposable workspaces, agent processes, tool mediation, repository snapshots, and work products.
5. **Verification and delivery plane:** independent checks, CI/CD coordination, artifact promotion, SCM review, and release/deploy handoff.
6. **Evidence and operations plane:** audit ledger, task/run links, traces, metrics, logs, evaluation records, backups, and administrative operations.

These are logical boundaries. A small deployment may combine them into fewer processes. A production environment may isolate them into different services, namespaces, accounts, or clusters.

### 5.2 Component responsibilities

#### Factory API and ingress

- Accept authenticated API calls, signed webhooks, operator commands, and optional portal submissions.
- Validate schema, source authenticity, authorization, scope, and idempotency key before creating work.
- Apply payload size limits and reject unsupported event types.
- Convert provider-specific requests into normalized task intents.
- Provide status and cancellation endpoints with authorization checks.

#### Task and workflow orchestrator

- Persist task state transitions before publishing downstream work.
- Use a transactional outbox or equivalent durable event mechanism for state/event consistency.
- Schedule bounded steps, handle retries, pause/resume, deadlines, cancellation, and dead-letter cases.
- Ensure externally visible operations use idempotency keys or explicit reconciliation.
- Distinguish retryable, terminal, policy-denied, provider-unsupported, and human-action-required outcomes.
- Avoid holding long-running agent processes inside request/response web handlers.

#### Policy and approval service

- Evaluate deterministic policy using authenticated principal, source, repository, task type, risk tier, environment, requested capabilities, and organization configuration.
- Return a structured decision: `allow`, `deny`, `require_approval`, or `allow_with_constraints`.
- Record policy version, matched rules, reason codes, and approver identity.
- Support policies as code or a versioned declarative format; an LLM may assist in classifying risk, but its classification is advisory input only.
- Fail closed for missing policy, unknown identity, invalid policy, and required security control failures.

#### Connector registry and capability catalogue

- Register adapters with identity, version, supported operations, required scopes, supported event sources, rate limits, and documented limitations.
- Perform startup health checks and periodic capability checks.
- Prevent a workflow from requesting an unsupported operation.
- Support organization-approved connectors only; no connector may self-register as trusted.
- Record connector package provenance and version for each task run.

#### Agent runtime adapter

- Create, start, observe, cancel, and collect output from an agent process or remote agent service.
- Pass a versioned task envelope, context references, repository snapshot, and explicit limits.
- Return structured outcomes and references to outputs; avoid relying on parsing arbitrary human-readable text for critical state.
- Declare isolation and execution guarantees; the core must not overstate them.
- Support local CLI, containerized CLI, Kubernetes job, hosted sandbox, framework runtime, and A2A-connected agent patterns as adapters where appropriate.

#### Workspace and tool broker

- Provision an ephemeral workspace with an explicit repository, ref, and allowed paths where supported.
- Mediate Git writes, model requests, MCP/API tool calls, artifact uploads, and network egress.
- Keep long-lived credentials out of the agent process whenever the provider permits proxying or identity federation.
- Enforce filesystem, network, CPU, memory, process, runtime, time, and spend limits appropriate to the chosen isolation technology.
- Destroy or quarantine workspaces after completion and preserve only explicitly allowed artifacts.

#### SCM adapter and change broker

- Read repository metadata and create/update branches, commits, draft PRs/MRs, review requests, and status links where supported.
- Use a narrowly scoped identity with repo-specific and operation-specific permissions.
- Never merge or approve a change through a default agent identity.
- Validate the target repository and base ref against policy before a write.
- Support safe reconciliation if a provider times out after applying a write.

#### Verification and CI/CD adapters

- Dispatch existing pipelines or a configured verifier and associate checks with task, commit, and run IDs.
- Keep verification credentials distinct from coding-agent credentials.
- Keep deployment identities distinct from both coding and CI identities.
- Require exact artifact digest or equivalent immutable identifier between validated build and deployment.
- Respect provider-side branch, environment, and approval protections; do not implement bypass paths.

#### Evidence ledger

- Store append-only task/run events or an integrity-protected equivalent.
- Keep a reference graph between intent, plan, policy decision, agent run, tool calls, commit, checks, PR/MR, approvals, artifacts, and deployment.
- Store content separately from metadata and apply different access/retention rules.
- Support export of a signed or hashed evidence manifest without requiring a specific SIEM or object store.
- Mark missing evidence as missing; do not infer success from absent errors.

### 5.3 Reference data flow

```mermaid
sequenceDiagram
    participant S as Tracker / trigger
    participant F as Factory API + orchestrator
    participant P as Policy + approvals
    participant A as Agent runtime in isolated workspace
    participant B as Broker / provider adapters
    participant V as Independent verifier / CI
    participant G as Git host
    participant H as Human reviewer
    S->>F: event + source identity + idempotency key
    F->>F: validate, normalize, persist TaskCreated
    F->>P: evaluate intent, repo, task class, requested actions
    P-->>F: allow, deny, constrain, or require approval
    opt approval required
      F->>H: show plan, scope, risk, and evidence
      H-->>F: approve, reject, or request changes
    end
    F->>A: task envelope + bounded workspace grant
    A->>B: request model, context, or tool operation
    B->>P: authorize each sensitive operation
    B-->>A: scoped result
    A-->>F: proposed diff + run result + evidence references
    F->>V: verify exact candidate commit/artifact
    V-->>F: checks and immutable result references
    F->>G: create/update branch and draft PR/MR
    G-->>F: change ID + review/check state
    F->>H: request review with evidence bundle
    H-->>G: review/approval through normal repository controls
    Note over F,G: Merge and deployment remain gated by the organization's systems and policy.
```

---

## 6. Provider-neutrality and adapter design

### 6.1 What “provider-neutral” means

Provider-neutrality means the core depends on **Factory Fabric domain contracts**, not vendor SDK objects or endpoint assumptions. It does not mean all systems implement identical features, nor that an adapter can always translate one provider's concept into another without information loss.

The platform should:

- Represent common operations with stable domain types.
- Represent provider-specific extensions explicitly and namespace them.
- Publish required and optional capabilities per adapter.
- Preserve original provider IDs, URLs, raw event references, and status values for traceability.
- Avoid false equivalence: e.g., a merge request and pull request can share a change-proposal abstraction while retaining provider-specific review semantics.
- Make unavailable capability visible before an agent run starts.

### 6.2 Candidate provider categories

Provider names are examples only, not endorsements, requirements, or implementation claims.

| Category | Examples to consider | Expected contract surface |
|---|---|---|
| Work tracker / demand | Jira, Azure DevOps, Linear, GitHub Issues, GitLab Issues, ServiceNow, custom REST | Read task, receive trigger, write status/comment/link, deduplicate event |
| Source control / review | GitHub, GitLab, Bitbucket, Azure Repos, Gitea/Forgejo | Clone/fetch, branch, commit/push or brokered write, PR/MR, checks, reviews |
| Coding-agent runtime | Claude Code, Codex, OpenHands, OpenCode, custom CLI, framework worker, remote agent | Create run, provide inputs, observe state, cancel, collect structured output |
| Model provider / AI gateway | LiteLLM, Apigee AI Gateway, Amazon Bedrock AgentCore Gateway, Azure AI Gateway/APIM, direct model APIs, local inference | Resolve model route, authenticate, invoke, expose usage/latency/errors, apply quotas |
| Tool and context plane | MCP servers, OpenAPI services, internal APIs, knowledge search, docs, CMDB | Discover capabilities, invoke/read, enforce resource scopes, record provenance |
| CI / verification | GitHub Actions, GitLab CI, Jenkins, Buildkite, Tekton, Argo Workflows, local verifier | Dispatch, stream/poll status, collect checks and artifacts, cancel |
| Artifact and registry | OCI registry, package registry, object store, provider-native artifacts | Write/read immutable artifact refs, checksums/digests, retention, signature metadata |
| Compute / workspace | Docker, Podman, Kubernetes Jobs, dedicated VM, hosted sandbox, customer runner | Provision, bound execution, observe, cancel, destroy/quarantine, declare isolation level |
| Identity / secrets | OIDC, OAuth2, SPIFFE/SPIRE, cloud workload identity, Vault, cloud secret manager | Resolve short-lived scoped identity, authorize actions, rotate/revoke, audit usage |
| Policy | OPA/Rego, Cedar, native authorization API, built-in expression evaluator | Evaluate context, return structured decision, version policy, explain rule result |
| Observability | OpenTelemetry-compatible collector/backends, cloud monitoring, SIEM | Export correlated traces/metrics/logs with configurable redaction and retention |

### 6.3 Adapter package model

Each adapter package should include:

- A manifest: name, version, provider, contract versions, required configuration, required scopes, declared capabilities, and isolation assumptions.
- A stable adapter interface and typed request/response schemas.
- Health and readiness checks that do not mutate customer data.
- Capability discovery and meaningful `unsupported` responses.
- Authentication guidance and least-privilege scope documentation.
- Timeouts, retry classifications, rate-limit handling, and idempotency behavior.
- Data classification, redaction behavior, and retention notes.
- Unit, contract, failure-mode, and provider sandbox tests.
- A support matrix mapping provider version/API behavior to adapter version.
- Upgrade and deprecation notes.

Third-party connector execution should be a separate trust decision. A connector plugin is privileged software because it can read and write organizational systems; installing it must require an administrator-controlled allowlist and provenance review.

### 6.4 Capability negotiation

The task planner should resolve the path against configured adapters before execution. Example capability vocabulary:

```yaml
connector: scm.github
version: 0.1.0
capabilities:
  repository.read: supported
  branch.create: supported
  commit.push: brokered
  change.draft.create: supported
  change.review.request: supported
  change.merge: disabled-by-policy
  checks.read: supported
limitations:
  - provider-side CODEOWNERS and environment protections remain authoritative
```

This is illustrative, not a finalized schema. `supported`, `unsupported`, `conditional`, and `disabled-by-policy` must be distinct states. A workflow must stop or request an alternative when a required capability is unavailable.

---

## 7. Domain model and API contracts

The initial contract should be provider-agnostic, versioned, machine-readable, and precise about identifiers, time, ownership, and retries. The following objects are proposed.

### 7.1 Core objects

- **TaskIntent:** source reference, requester principal, requested outcome, repository scope, acceptance criteria, urgency, data classification, and idempotency key.
- **Task:** stable factory identity, normalized intent, status, timestamps, policy binding, owner, correlation IDs, and external source references.
- **Plan:** versioned steps, dependencies, expected artifacts, acceptance criteria, estimated risk, context references, and author/approval state.
- **PolicyDecision:** decision, applicable policy version, constraints, reason codes, evaluator identity, timestamp, and approval requirements.
- **Approval:** subject, action, scope, decision, approver, rationale, expiration, and policy context. An approval is specific and non-transferable by default.
- **Run:** task/plan version, runtime adapter, agent identity, workspace, limits, lifecycle, attempt number, start/end reason, and evidence pointers.
- **ToolInvocation:** tool identity and version, operation, resource scope, decision, timestamps, result code, and redacted evidence reference.
- **ChangeProposal:** repository, source/base refs, branch, commit(s), PR/MR identity, status, and immutable diff/tree references where allowed.
- **CheckResult:** check provider, run ID, candidate digest/commit, status, timestamps, output references, and verifier identity.
- **Artifact:** content digest, media type, provenance, source run, storage reference, signature/attestation references, and retention class.
- **DeploymentOutcome:** environment, immutable artifact digest, pipeline identity, approval links, deployment status, rollback reference, and telemetry window.
- **EvidenceEvent:** append-only event ID, event type, actor identity, subject/task/run IDs, correlation IDs, timestamp, policy version, payload classification, and content hash.
- **ConnectorInstance:** package/version, configuration reference, principal, scopes, capabilities, health, and admin approval state.

All objects should use opaque stable IDs, UTC timestamps, explicit schema versions, and separate human-readable names. Secrets and raw prompt/code payloads must not be fields in general-purpose event records.

### 7.2 Task lifecycle

Proposed state machine:

```mermaid
stateDiagram-v2
  [*] --> Received
  Received --> Validating
  Validating --> Rejected: invalid / unauthorized / out of scope
  Validating --> Queued: valid + idempotent
  Queued --> Planning
  Planning --> NeedsInput
  Planning --> AwaitingApproval
  Planning --> Ready
  AwaitingApproval --> Rejected: denied / expired
  AwaitingApproval --> Ready: approved
  Ready --> Running
  Running --> Verifying
  Running --> NeedsInput: agent asks / blocked
  Running --> Failed: terminal failure
  Running --> Cancelled
  Verifying --> ChangesRequested
  Verifying --> AwaitingReview
  Verifying --> Failed: checks fail / policy violation
  ChangesRequested --> Queued: bounded retry approved
  AwaitingReview --> Completed: accepted / merged outcome recorded
  AwaitingReview --> ChangesRequested
  AwaitingReview --> Cancelled
  Failed --> Queued: explicit retry permitted
  NeedsInput --> Queued: human response
  Completed --> [*]
  Rejected --> [*]
  Cancelled --> [*]
```

The state names may be revised, but transition authority must be clear. Agents may emit a proposed status; only the orchestrator and authorized humans can commit state transitions. External events can update provider-derived state after authenticity and idempotency checks.

### 7.3 API surface (candidate)

Use versioned HTTP APIs and an event contract. Exact schemas and auth bindings are an ADR deliverable.

- `POST /v1/tasks` — submit task intent.
- `GET /v1/tasks/{task_id}` — read current state and safe evidence links.
- `POST /v1/tasks/{task_id}:cancel` — request cancellation.
- `POST /v1/tasks/{task_id}:retry` — request an authorized retry.
- `GET /v1/tasks/{task_id}/events` — stream or page task events.
- `POST /v1/approvals/{approval_id}:decide` — record an authenticated approval decision.
- `GET /v1/connectors` — list approved connectors and declared capabilities (admin scope as needed).
- `POST /v1/webhooks/{connector_id}` — provider event ingress with signature verification and replay protection.
- `GET /v1/evidence/{evidence_id}` — retrieve evidence metadata under authorization; content may be elsewhere.

Every mutating API should define authentication, authorization, idempotency, optimistic concurrency, error semantics, audit event, and rate-limit behavior. Long-running operations return stable task/run references rather than holding an HTTP request open. Streaming is optional and must have polling fallback.

### 7.4 Event model

Event names should describe facts that have happened (`TaskCreated`, `PlanApproved`, `RunStarted`, `CheckCompleted`) rather than commands disguised as facts. Commands and events must be distinct. Delivery is assumed at-least-once unless a transport provides stronger guarantees; consumers must be idempotent.

Each event carries an event ID, schema version, source, subject, occurrence time, task/run/correlation IDs where applicable, actor identity, and a classified payload. Sensitive payloads should be referenced by scoped content URI/digest rather than copied into every bus message.

---

## 8. Security, trust, and governance model

### 8.1 Security objectives

- Prevent an untrusted task, repository file, model output, MCP result, webhook, or agent tool response from changing policy or granting authority.
- Limit what an agent can read, execute, modify, and reach over the network.
- Prevent an agent from obtaining long-lived credentials or self-approving, self-merging, or directly deploying its changes.
- Preserve user and workload identity through connector operations.
- Make privileged operations attributable to a principal and a specific policy decision.
- Protect source, prompts, logs, artifacts, and evidence with explicit data boundaries.
- Degrade safely when policy, identity, audit storage, or a required security service is unavailable.

### 8.2 Trust boundaries

1. **External event boundary:** tracker payloads and webhook fields are untrusted until signature, issuer, replay, and scope checks succeed.
2. **Planning boundary:** requirements and retrieved documents may contain malicious or conflicting instructions; treat them as data, not platform policy.
3. **Agent workspace boundary:** agent output and repository code are untrusted executable content. Workspace isolation must match risk.
4. **Tool boundary:** every operation is separately authorized against user/task/repository/resource scope. Tool discovery is not permission.
5. **Provider boundary:** each adapter has credentials and network access to its provider; isolate adapters with different trust levels where practical.
6. **Source-control boundary:** branch and PR/MR operations use a write broker or narrowly scoped service identity; server-side branch protection remains authoritative.
7. **CI/CD boundary:** untrusted PR verification and privileged deployment do not share runner pools or identities.
8. **Evidence boundary:** metadata is not the same sensitivity class as prompt contents, source patches, test logs, or customer data.
9. **Production boundary:** deployments target separately authorized environments with immutable artifacts and explicit approvals.

### 8.3 Default authorization posture

- Deny if the principal, repository, target ref, connector, policy, or task scope cannot be resolved.
- Begin with observe-only/propose-only operation; enabling writes is explicit and scoped.
- Bind short-lived grants to task ID, run ID, repository, allowed operation, and expiry.
- Recheck authorization at the moment of a sensitive action; a plan-time approval is not automatically a write-time token.
- Keep merge and production deployment outside agent credentials.
- Use independent identities for controller, agent, verifier, change broker, and deployment runner.
- Require human approval for configured risk classes and actions that cannot be safely bounded.
- Make kill switch, revoke, cancel, and quarantine operations available to platform operators.
- Do not allow connector config from a task payload or repository file to override operator policy.

### 8.4 Threats to design for

- Prompt injection in issue text, code comments, documentation, web pages, CI logs, and tool results.
- Malicious repository code executing during build/test or attempting workspace escape.
- Webhook forgery, replay, duplicate delivery, or cross-tenant/repository confusion.
- Secret exfiltration through prompts, logs, tool output, generated artifacts, or model telemetry.
- Over-permissioned agent, runner, broker, connector, or approval identity.
- Compromised or malicious adapter package and dependency supply chain.
- Time-of-check/time-of-use drift between reviewed commit, verified artifact, and deployed artifact.
- Event loss or duplicate writes caused by worker crash after provider success but before state update.
- Resource exhaustion, cost runaway, infinite repair loops, and denial of service.
- Evidence alteration, repudiation, incorrect actor attribution, or excessive retention.
- Cross-task leakage through shared workspaces, caches, model context, or persistent agent memory.

Threat modeling should use a recognized method such as STRIDE or an equivalent system-specific analysis and be revised as components and trust assumptions change. The threat model itself should list mitigations, residual risk, verification method, and accountable owner.

### 8.5 Secrets and sensitive content

- Store secret material in a customer-selected secret manager or external workload identity system; the factory database stores references, not secret values.
- Prefer federation and short-lived tokens over static credentials.
- Redact by default. Allow prompt/tool payload logging only through explicit configuration, narrow access, retention limits, and documented purpose.
- Make prompt capture, source diff capture, raw tool arguments, and model request/response capture separate switches.
- Never place secrets in task prompts or general logs.
- Provide retention and purge behavior for event metadata, content objects, workspace snapshots, and cached context independently.
- Emit telemetry attributes that identify provider/model/run while preventing accidental high-cardinality or sensitive payload capture.

### 8.6 Human approvals

An approval should name the exact subject and action, e.g. “allow this plan for repository X” or “approve deployment of artifact digest Y to production.” It should be time-bound and invalidated by material changes to plan, code, target, risk, or policy version. An approval response must be authenticated and auditable. Avoid generic “approve everything” controls in normal operation.

---

## 9. Reliability and operational behavior

### 9.1 Durable orchestration

- Persist state before acknowledging accepted work.
- Use transactional outbox/inbox or equivalent to avoid losing state transitions when event publication fails.
- Maintain idempotency keys at ingress and for each external write.
- Make retries bounded, classified, jittered, and visible.
- After ambiguous provider timeouts, reconcile current provider state before repeating an action.
- Include lease/heartbeat behavior for workers and a recovery path for orphaned runs.
- Support cancellation as a request that propagates to runtime, tool calls, CI jobs, and workspace cleanup; report if a provider cannot confirm cancellation.
- Keep terminal task outcomes immutable except for explicit, linked follow-up tasks or administrative corrections.

### 9.2 Availability and recovery

Production profile requirements should define recovery point objective (RPO), recovery time objective (RTO), backup scope, restore rehearsal, queue durability, database failover, artifact retention, and connector credential recovery. No HA or disaster-recovery guarantee is claimed by this design document.

### 9.3 Degraded modes

- If a model endpoint is unavailable, queue or fail the step; do not silently route to an unapproved provider.
- If a required policy engine is unavailable, block sensitive actions.
- If evidence persistence is unavailable, do not claim a successful audited completion; stop or buffer only if the buffer is durable and bounded.
- If an optional observability backend is down, preserve task execution only where local policy permits and surface telemetry loss.
- If a connector loses credentials or a capability check fails, mark that connector unavailable and prevent dependent tasks from starting.

---

## 10. Deployment and scaling model

The design should permit multiple profiles without splitting the domain model.

### 10.1 Local evaluation profile

- Single operator or developer, one organization, mock or local providers.
- Local persistent database and queue; Docker/Podman/local subprocess as configured.
- Safe demo mode with no external writes by default.
- Not a production security boundary for untrusted multi-user workloads.

### 10.2 Small-team self-hosted profile

- One organization, modest concurrency, durable relational storage and queue.
- Separate worker processes; isolated execution jobs; external secret manager optional but recommended.
- Manual approval surface and one or more connectors.
- Backup, upgrade, and data retention guidance required.

### 10.3 Enterprise profile

- Multi-team/repository policy, horizontal control-plane scale, durable eventing, delegated administration, SSO/workload identity federation, tenant boundaries, audit export, rate/cost budgets, connector allowlists, and controlled upgrades.
- Execution may use dedicated worker accounts, VM/microVM sandboxes, Kubernetes jobs, hosted customer-controlled compute, or other adapters.
- Optional network isolation and private connectivity are deployment capabilities, not universal assumptions.
- HA and compliance support claims require implementation evidence and independent review.

### 10.4 Cloud and infrastructure neutrality

The core must not assume Azure, AWS, GCP, or any cloud-specific identity, queue, database, registry, or Kubernetes service. Infrastructure modules may be provided for several platforms, but all must implement the same operational contract and clearly declare provider-specific dependencies. The smallest install should avoid cloud-specific components entirely where practical.

### 10.5 Kubernetes position

Kubernetes is a useful execution and deployment option, not a prerequisite for the product concept. A K8s adapter must document namespace, service account, network policy, node isolation, pod security, secret delivery, image provenance, and cleanup assumptions. Namespace separation alone is not sufficient security isolation.

---

## 11. Observability, evidence, and evaluation

### 11.1 Correlation

Every relevant signal should correlate where possible through factory task ID, run ID, external ticket ID, repository ID, commit SHA, CI run ID, PR/MR ID, artifact digest, deployment ID, and trace ID. Avoid putting user identity, prompt text, issue titles, file paths, or secrets in high-cardinality metric labels.

### 11.2 Signals

- **Metrics:** queue depth and age, step duration, run success/failure, policy outcomes, retries, cancellation latency, provider errors/rate limits, spend by budget class, verification pass rate, human wait time, and connector health.
- **Traces:** ingress → orchestration → policy → runtime → tool/gateway → verifier → SCM write; avoid capturing sensitive bodies by default.
- **Logs:** structured operational events, actor/connector IDs, error categories, and evidence links with redaction.
- **Evidence:** plans, scoped tool actions, diffs or immutable references, check reports, approval decisions, artifact digests, and deployment outcomes.

### 11.3 Outcome metrics

Measures should reward accepted, safe, useful outcomes—not activity volume. Candidate metrics:

- Accepted change rate and rejection reasons.
- Median time from eligible task to reviewed change proposal.
- Human review effort and time waiting for human input.
- Verification failure and repair-loop rates.
- Rollback/change-failure rate after deployment.
- Cost per accepted outcome, separated by provider/model and task class.
- Connector reliability and unsupported-capability frequency.
- Policy denials, approval overrides, and incidents by risk class.
- Evidence completeness and reproducibility rate.

Do not treat PR count, lines changed, token count, or agent autonomy percentage as standalone measures of quality or engineering productivity.

### 11.4 Evaluation approach

Create reproducible evaluation datasets and scenarios before tuning orchestration. Include success, ambiguous request, unsupported provider capability, injection attempt, secret bait, flaky CI, provider timeout after write, cancellation, human change request, and unsafe deployment requests. Compare accepted outcome, regression, evidence, cost, latency, and policy behavior. Keep evaluation results tied to exact config, adapter, model route, and runtime versions.

---

## 12. Performance and scale requirements (targets to validate)

These are design targets, not current guarantees. Establish a baseline with representative provider latency and workload before fixing release SLOs.

- Intake acknowledgement should be fast and independent of a long agent run; return a task ID after durable acceptance.
- Queue and orchestration operations should scale horizontally without duplicate task execution beyond configured concurrency.
- Per-organization, per-repository, per-runtime, and global concurrency limits should be configurable.
- Each task should support time, token/cost, retry, context size, workspace resource, and tool-call budgets where the underlying provider allows enforcement.
- Backpressure should be visible; overload should queue or reject according to policy rather than silently dropping work.
- Connector API usage must respect provider pagination, rate limits, and retry-after behavior.
- Retention and event volume should be configurable with an export/archive strategy.

---

## 13. Configuration and operator experience

Configuration should be declarative, versioned, validated before activation, and separable into:

1. **Platform config:** storage, queue, ingress, auth, encryption, logs, retention, deployment profile.
2. **Connector config:** provider endpoint, credential reference, scopes, network policy, declared capabilities.
3. **Factory policy:** allowed sources/repositories, task types, risk tiers, execution limits, approval rules, output mode.
4. **Workflow config:** task-class routing, planner/runtime/verifier choices, CI jobs, evidence requirements, timeout and retry plan.
5. **Repository config:** branch/base ref, allowed paths, expected checks, code owners, data classification, release policy.

Secret values must not be accepted in source-controlled YAML by default. Provide config validation, dry-run, diff, rollback, and policy simulation surfaces. The first release may expose CLI and API before a full UI, but security and approval workflows must remain usable without undocumented manual database edits.

---

## 14. Packaging, compatibility, and software supply chain

Before a production implementation is released, define:

- Supported OS/architecture/runtime versions and deployment support window.
- Versioning and API compatibility policy.
- Database migration, rollback, backup, and restore procedure.
- Reproducible build and release provenance.
- Signed artifacts and checksums; container image digest pinning.
- Dependency inventory/SBOM and vulnerability response process.
- Secret scanning, dependency scanning, static analysis, and isolated build pipeline.
- Connector signing/provenance or equivalent administrator-controlled trust process.
- Upgrade strategy for core and adapters, including compatibility tests.
- Security advisory channel and supported-version policy.

No install command or supported platform is claimed until it exists and is verified.

---

## 15. Standards and protocols

Standards can reduce bespoke transport work, but they do not define the complete factory domain or replace security design.

| Standard | Intended fit | Boundary / caution |
|---|---|---|
| [Model Context Protocol (MCP)](https://modelcontextprotocol.io/specification/2025-11-25) | Expose tools, resources, and prompts to compatible agent hosts | Tool discovery is not authorization. The factory still scopes and authorizes calls, tracks side effects, and treats returned content as untrusted. |
| [Agent2Agent (A2A)](https://a2a-protocol.org/latest/specification/) | Interoperate with independent agent systems and task-capable remote agents | It does not replace task-tracker semantics, code workspace isolation, policy, evidence, or source-control review. |
| [CloudEvents](https://github.com/cloudevents/spec) | Common envelope for events from systems and internal workflows | Event meaning, deduplication, ordering, delivery guarantees, and state transitions remain application responsibilities. |
| [OpenTelemetry](https://opentelemetry.io/) | Standard export and correlation for traces, metrics, and logs | Telemetry may contain sensitive prompts, tool arguments, and outputs. The GenAI semantic conventions are evolving; use an explicit capture/redaction policy. |
| [OpenAPI](https://spec.openapis.org/oas/latest.html) | Document and generate HTTP API/connector surfaces | An API schema does not define business semantics, auth scopes, retries, or safe side-effect handling. |
| [OCI image/artifact specifications](https://opencontainers.org/) | Portable packaging and immutable image references | OCI does not establish that an image is trusted or safe; provenance, signature verification, and runtime isolation are separate controls. |
| [SPIFFE](https://spiffe.io/docs/latest/spiffe-about/overview/) / OIDC | Workload identity and federated access where supported | Identity issuance and federation must be configured by the operator. Provider-specific authorization still applies. |
| [OpenFeature](https://openfeature.dev/specification/sections/providers/) | Example of a vendor-neutral provider abstraction pattern | Feature flags are not the core problem domain; this serves as an interface-design precedent only. |

The specification and SDK versions supported by a release must be pinned in release documentation. Avoid claiming support for a newly published protocol revision until conformance behavior is tested.

---

## 16. Phased implementation plan

### Phase 0 — Product definition (current)

- Agree on name, users, product boundary, principles, architecture, security model, license, governance, and initial use case.
- Gather deployment constraints and provider demand from likely adopters.
- Publish architecture decision records for unresolved high-impact choices.

**Exit:** reviewed scope, threat model, contract proposal, ownership and contribution process.

### Phase 1 — Contract-first foundation

- Define task/run/event/evidence schemas and lifecycle transition rules.
- Define connector manifests, capability negotiation, auth context, error taxonomy, retry/idempotency, and conformance suite.
- Define local development profile and mock adapters.

**Exit:** contract examples can describe one workflow without vendor types leaking into the core.

### Phase 2 — Minimal reviewable vertical slice

- One intake source, one agent runtime, one source-control host, one verifier, one durable store, one approval path.
- Run only against an explicitly configured test repository.
- Produce a draft PR/MR and a machine-readable evidence bundle; do not auto-merge or deploy.

**Exit:** repeatable acceptance suite covers duplicate webhook, timeout-after-write, cancellation, unauthorized repository, policy denial, and successful reviewable proposal.

### Phase 3 — Connector ecosystem

- Add additional tracker, SCM, runtime, model gateway, runner, and telemetry adapters based on contributor demand.
- Publish compatibility tables and conformance results per release.
- Provide migration and provider-switch examples.

**Exit:** at least two choices in each high-coupling category, with demonstrated provider substitution preserving task semantics and evidence.

### Phase 4 — Production readiness

- Harden identity, sandboxing, queue/database HA, policy, audit, backup/restore, upgrades, incident response, and supply-chain controls.
- Commission external security review and publish findings/remediation status.
- Define and measure SLOs for supported deployment profiles.

**Exit:** explicit operational evidence and support policy. A feature list alone is not enough.

---

## 17. Acceptance criteria for the first implementation

The first executable release should not be called a functioning software factory until all of these are demonstrable:

1. A task enters through an authenticated source and receives a stable, durable task ID.
2. Replaying the same source event does not create duplicate externally visible work.
3. Task state and event history survive process restart.
4. Policy can deny a repository, task type, tool call, or write action before execution.
5. An approval is bound to the exact plan/scope and becomes invalid after material change.
6. The agent runs in the declared workspace boundary with explicit time/resource/network/tool limits.
7. The agent has no default merge or production deployment identity.
8. Sensitive tool actions are authorized at call time and leave an audit event.
9. A verifier checks the exact candidate commit or artifact that is proposed for review/deployment.
10. The result is a draft PR/MR or equivalent review object linked to the originating task.
11. The source-control provider's required checks and human review remain in force.
12. Provider timeout after a successful write is reconciled without duplicate PRs/branches.
13. Cancellation and cleanup are observable, including cases where a provider cannot confirm termination.
14. Evidence can be exported and independently inspected, with sensitive content omitted/redacted according to configuration.
15. Replacing one provider adapter preserves core task IDs, lifecycle semantics, policy decisions, and evidence relationships.
16. Unsupported capabilities fail clearly before the system makes a misleading promise to the operator.
17. A no-side-effect demo mode can exercise the lifecycle without external credentials or repository writes.

---

## 18. Open design decisions

These questions should become short Architecture Decision Records (ADRs), not hidden assumptions:

1. Which language and runtime best support reliable adapters, isolated workers, and broad community contribution?
2. Which durable workflow approach should the reference implementation use, and what is the minimal viable alternative for local mode?
3. Should connectors run in-process, as separate services, or both? How is a connector's privilege bounded?
4. Which storage contract is core: PostgreSQL only, SQL abstraction, or pluggable persistence from day one?
5. What is the normative task/event schema format and compatibility policy?
6. Which workflow files should be declarative versus ordinary code?
7. How do we map end-user permissions onto service identities when providers cannot impersonate users?
8. What is the supported definition of “isolated workspace,” and how do profiles declare different assurance levels?
9. Which artifact types may be retained by default, and for how long?
10. How will evidence export prove integrity without forcing one database or object store?
11. Is multi-tenancy a core requirement or should the first production version support one installation per trust domain?
12. Should the reference operator experience start with CLI, web UI, or API plus an existing IDP portal?
13. How should the project govern versioned connectors, breaking changes, and security response?
14. How should project governance and contribution terms be established before the first code contribution?
15. Which exact first vertical-slice providers best test neutrality without turning the project into a shallow connector demo?

### Recommended initial vertical slice

Choose one common set based on active contributors, not ideology. It should include:

- One issue source with webhook idempotency.
- One isolated coding runtime that can produce structured outputs and be cancelled.
- One Git host with draft PR/MR creation.
- One external verifier that runs independently of the coding agent.
- One model-access path and one policy decision point.
- A human approval path and evidence export.

The architecture should keep the selected products behind adapters so the first stack does not become the product definition.

---

## 19. Risks and mitigations

| Risk | Why it matters | Design response |
|---|---|---|
| Abstraction becomes the lowest common denominator | Important provider capabilities disappear or are misrepresented | Capability negotiation, namespaced extensions, provider feature matrix, explicit unsupported states |
| Connector matrix expands before core is useful | Maintenance burden and shallow integration quality | One complete vertical slice, then contributors add adapters against conformance tests |
| Agent output is treated as verified truth | Self-review and model confidence are not reliable controls | Independent deterministic checks, review gates, evidence links, exact commit binding |
| “Self-hosted” is mistaken for secure | Operators can deploy unsafe defaults or weak isolation | Threat model, secure profiles, explicit assumptions, hardening guide, independent review |
| Agent runtime exposes credentials | Source or production access can be compromised | Brokered operations, short-lived identity, distinct principals, egress controls, secret redaction |
| Long-running workflows lose state | Duplicate writes, orphaned jobs, inconsistent tickets | Durable state, inbox/outbox, idempotency, reconciliation, dead-letter and recovery procedures |
| Scope balloons into a universal DevEx platform | Delays first evidence-bearing path and blurs responsibilities | Narrow product boundary and published non-goals |
| Standards change quickly | Premature coupling causes compatibility churn | Pin supported versions, isolate protocol adapters, add conformance tests, document maturity |
| Community adoption is low | Platform value depends on integrations and operating feedback | Clear README, quick demo when available, issue templates, contribution path, public roadmap, real use cases |
| Project name collides or is not protectable | Confusion with existing projects and rebranding cost | Treat name as working title, search package/registry/trademark use before first stable release |

---

## 20. Glossary

- **Agentic Software Factory (ASF):** an operating model that moves engineering intent through bounded agent work, verification, review, delivery, and feedback.
- **Control plane:** components that schedule, govern, track, and authorize work.
- **Execution plane:** components that run agent code, CI checks, or deployment jobs.
- **Connector / adapter:** a provider-specific implementation of a versioned Factory Fabric contract.
- **Capability:** an operation or guarantee an adapter explicitly supports.
- **Evidence:** machine- or human-verifiable record tied to a specific task, run, commit, artifact, policy decision, or deployment.
- **Workspace:** bounded environment in which a coding runtime can inspect and modify a source tree.
- **Change proposal:** branch/PR/MR or provider-specific object submitted for review.
- **Broker:** trusted component mediating a sensitive action or credential on behalf of an untrusted agent.
- **Risk tier:** policy-defined classification used to select allowed actions and approvals; not a model's final authority.
- **Durable orchestration:** execution whose state, retries, timers, and recovery survive process restart.
- **Provider-neutral:** core logic uses project-owned contracts and clearly reports provider-specific capability differences.

---

## 21. References

These references inform the proposed interoperability and telemetry approach. They are not dependencies until an ADR and implementation select them.

- [MCP specification](https://modelcontextprotocol.io/specification/2025-11-25) and [official SDK documentation](https://py.sdk.modelcontextprotocol.io/).
- [A2A specification](https://a2a-protocol.org/latest/specification/).
- [CloudEvents specification](https://github.com/cloudevents/spec) and [CNCF project page](https://www.cncf.io/projects/cloudevents/).
- [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/). The registry warns that prompt/tool attributes may contain sensitive data and marks conventions as evolving; telemetry capture must be configurable.
- [OpenFeature Provider specification](https://openfeature.dev/specification/sections/providers/) as an example of a vendor-neutral interface around provider implementations.
- [SPIFFE overview](https://spiffe.io/docs/latest/spiffe-about/overview/) for platform-agnostic workload identity concepts.
- [OpenAPI specification](https://spec.openapis.org/oas/latest.html) for HTTP API description.

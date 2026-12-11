# Enterprise Workflow Accelerator
## Copilot implementation brief and management demo specification

**Status:** Proposed architecture / pilot scope | **Date:** December 11, 2026 | **Language:** US English

> **Mission:** From a project name to a governed, running Flowable workflow backend in a development environment, with minimal developer interaction. This is a reusable platform capability, not a single business workflow or an autonomous production deployment agent.

## 1. Instructions to GitHub Copilot / implementation agent

Use this file as the architectural brief and implementation backlog. First inspect the authorized workspace, existing GitLab repositories, common Maven parent/BOM/starter, approved build and deployment templates, Flowable Enterprise license and dependency conventions, and organizational security and infrastructure standards. Do not assume access to any system or credentials. Produce a discovery report listing actual paths and versions, gaps, implementation plan, and questions. Use placeholders for unresolved information; never invent internal artifact coordinates, URLs, Kubernetes namespaces, credentials, or working integrations. Do not overwrite existing projects or change shared infrastructure without approval. Implement in phases, starting with a local deterministic generator and mock adapters, then a sandbox integration. Use the companion HTML prototype as UX guidance, not backend source code. All examples in this document are illustrative and must be reconciled with enterprise standards before execution. Do not claim integration success until actual evidence exists.

## 2. Executive proposal

Today, a developer spends approximately one or two working days manually creating a GitLab project, selecting compatible Java/Flowable/Spring Boot versions, integrating shared dependencies, preparing CI, building a container, configuring deployment, and troubleshooting first startup. This is the user's estimate, not a measured baseline. Repeating these steps introduces inconsistent versions, security drift, duplicated work, and avoidable support requests.

The proposal is a golden path for Flowable-based orchestration and process automation. A developer enters only a project name (all remaining required parameters are preconfigured by an authorized platform administrator), reviews the resolved plan, and clicks Create. The system creates a private repository in the approved GitLab namespace, generates an IntelliJ-ready Maven application, packages a sample Flowable model as a JAR dependency, builds/tests/scans the executable backend, publishes an OCI-compatible Docker image to organizational Artifactory, deploys to an approved Kubernetes development environment, and verifies a sample process end to end. Return a dashboard with the repo, commit, pipeline, image digest, deployment, health and smoke-test evidence. Higher environments follow existing approvals, not the one-click default.

### Business outcomes and pilot measures

| Measure | Current estimate | Pilot target (not a guarantee) |
|---|---|---|
| Hands-on developer setup time | 8–16 hours | 5–15 minutes |
| End-to-end elapsed provisioning time | To be measured | Illustrative 10–30 minutes when infrastructure is ready; queue/approval time excluded only if reported separately |
| Manual setup effort reduction | Baseline to be validated | Greater than 90% |
| Template compliance | Measure baseline | 100% of pilot repos pass mandatory controls |
| First-run success | Measure baseline | At least 90% of eligible pilot requests without manual intervention |

Example: 20 projects/year × (12 baseline hours − 0.25 developer hours) = 235 gross engineer hours saved, about 29.4 eight-hour days, excluding build/run maintenance costs. Net benefit = gross savings minus platform build/maintenance/support hours. Measure real medians and P90, including failures and manual recovery; do not represent targets as achieved results or imply business logic delivery is automated. Baseline includes setup through first smoke test, not development of business-specific models. Pilot with 2–3 distinct teams/applications before scaling.

## 3. Architecture decisions and boundaries

- Java 17 baseline, Spring Boot approved patch, Flowable Enterprise 3.17.x approved patch, Maven, GitLab CI, organizational Artifactory, Kubernetes. PostgreSQL is the proposed default persistent engine database, subject to platform approval. React 19 is a separate future consumer, not part of this backend MVP. Do not provision unnecessary Elasticsearch, Azure storage, UI, or full Flowable Work/Design infrastructure unless the approved enterprise starter/model profile requires it.
- The AI/MCP layer is optional UX, not the provisioning engine. The accelerator API/CLI must produce the same result without AI. No free-form AI generated production code, YAML, shell, SQL, or arbitrary URLs in the provisioning path. Use deterministic templates, an allowlisted catalog, validated parameters, policy checks and explicit authorization. AI may interpret intent, call typed tools, explain errors and suggest next actions.
- Centralize standards without a runtime dependency on a central provisioning service. Each created application owns its release, business logic and workflow definitions. A central Maven parent/BOM controls compatible dependencies and plugin management; a common starter supplies reusable runtime auto-configuration; a versioned template controls generated layout; a versioned shared CI component controls pipelines. Reuse existing components where possible; do not duplicate the existing commons-workflow capabilities.
- Maven dependency coordinates resolve through Artifactory or the approved Maven repository. GitLab repository path is the source/ownership reference, not a Maven dependency. Separate the Git source repository, Maven package repository, OCI registry and Kubernetes workload.
- Configure the versions centrally but pin an exact tested tuple in generated project metadata/POM. GitLab CI validates that tuple and uses it consistently. Do not allow a mutable CI environment variable to silently change Maven dependencies or local IDE behavior. Approved upgrade = compatibility test + versioned catalog release + explicit application merge request. Never use `latest` tags or floating template refs. Confirm Java/Boot/Flowable and transitive dependencies for the exact enterprise patch and security policy. Flowable 3.17 patch releases have different Boot compatibility; do not assume all 3.17 versions support Boot 3.5.
- Backend API is headless. Expose approved business APIs, authentication, task operations, and observability, not the full unauthenticated engine admin surface. Flowable Design is an authoring tool, not bundled into the runtime image; a local control app, if needed, stays out of higher-environment builds.
- MVP scope: default BPMN sample; evaluate CMMN and DMN profiles after base engine proof. No customer data, production provisioning, environment-specific business integrations, React frontend, unrestricted AI agent, or migration of in-flight cases in MVP.

### Logical architecture

```mermaid
flowchart LR
  D[Developer / IDE / Portal] --> M[AI host + MCP client]
  D --> A[Provisioning API / CLI]
  M --> T[Typed MCP tools]
  T --> A
  A --> P[Identity, authorization and policy]
  A --> C[Versioned catalog + templates]
  A --> O[Durable provisioning orchestrator]
  O --> G[GitLab project + CI]
  G --> R[Artifactory Maven / OCI]
  G --> K[Kubernetes DEV via approved deploy path]
  K --> DB[(Approved persistent database)]
  O --> E[Audit + status evidence]
  K --> S[Health + workflow smoke test]
  S --> E
  F[Future React 19 app] -. authenticated APIs .-> K
```

### Ownership

Platform team owns catalog, provisioning API, adapters, approved templates, CI component, version compatibility and support. Application team owns generated repo, model/business implementation, tests, security review and lifecycle. Infrastructure team owns runners, registries, namespaces, networking, secrets and deployment policies. Security/architecture approves golden paths and exceptions. Named owners and a template upgrade/deprecation process are required.

## 4. Central components and proposed repositories

Names below are suggested logical names, not actual internal paths. They may be combined into one platform repository if appropriate. Keep existing enterprise names if already present.

| Component | Purpose |
|---|---|
| `commons-workflow` | Existing shared Maven parent/BOM and starter, if available; approved dependency and runtime defaults |
| `workflow-accelerator` | Generator library, API, MCP adapter, orchestration, job status, policy validation and test adapters |
| `workflow-templates` | Immutable versioned source templates and sample models, template schema, migration notes |
| `workflow-ci-templates` | Versioned shared CI configuration for test, package, scan, publish, deploy, verify |
| `workflow-catalog` | Approved profiles, namespaces, exact version tuples, artifact coordinates, runner and environment policies |
| `workflow-deployment-config` (optional) | Existing GitOps / Helm config target, if required by the organization |

MVP can combine catalog/templates/CI in one centrally governed Git repo to reduce operational complexity. A shared parent/starter should be released separately from generated apps. GitLab custom project templates may be used if the installed edition/version supports them; otherwise render a template and commit files using approved GitLab API or Git operations. Do not require premium features without discovery.

## 5. Administrator configuration / catalog contract

Maintain catalog as code, reviewed via MR and versioned. UI must not expose raw secrets. The selected authorized profile derives the namespace, coordinates and environment from identity/team context. If several profiles apply and no default exists, stop and request selection rather than guess. Example YAML (not runnable; replace placeholder values in secure internal workspace):

```yaml
schemaVersion: 1
profiles:
  - id: flowable-headless-dev
    template:
      sourceProject: '<TEMPLATE_GITLAB_PROJECT>'
      ref: '<IMMUTABLE_TEMPLATE_REF>'
    gitlab:
      baseUrl: '<GITLAB_BASE_URL>'
      namespaceId: '<APPROVED_NAMESPACE_ID>'
      namespacePath: '<APPROVED_NAMESPACE_PATH>'
      visibility: private
      defaultBranch: main
    java: 17
    versions:
      springBoot: '<APPROVED_EXACT_BOOT_VERSION>'
      flowableEnterprise: '<APPROVED_EXACT_3.17_PATCH>'
      commonsWorkflow: '<APPROVED_COMMONS_VERSION>'
      ciTemplateRef: '<IMMUTABLE_CI_REF>'
    commons:
      sourceProject: '<COMMONS_GITLAB_PATH>'
      parentGroupId: '<PARENT_GROUP>'
      parentArtifactId: '<PARENT_ARTIFACT>'
      starterGroupId: '<STARTER_GROUP>'
      starterArtifactId: '<STARTER_ARTIFACT>'
    maven:
      groupIdPrefix: '<APPROVED_GROUP_PREFIX>'
      repositoryUrl: '<APPROVED_MAVEN_REPO_URL>'
    registry:
      host: '<ARTIFACTORY_OCI_HOST>'
      repository: '<DOCKER_REPOSITORY>'
    ci:
      project: '<CI_TEMPLATE_PROJECT>'
      file: '<CI_TEMPLATE_FILE>'
      runnerProfile: '<APPROVED_RUNNER_PROFILE>'
    deployment:
      strategy: '<APPROVED_GITOPS_OR_PIPELINE>'
      environment: dev
      namespace: '<APPROVED_DEV_NAMESPACE>'
      databaseBinding: '<EXISTING_DB_SERVICE_OR_APPROVED_PROVISIONER>'
      secretRefs: ['<DB_SECRET_REF>', '<FLOWABLE_LICENSE_REF>']
      autoDeployDev: true
      productionAllowed: false
    model:
      type: bpmn
      sampleKey: acceleratorDemo
```

Config precedence: security policy > approved catalog/profile > permitted validated application inputs. Users cannot override protected versions, namespaces, image destinations or environment boundaries. Persist sanitized catalog snapshot/digest with each request. Secrets are bound at execution/runtime via approved vault or workload identity, never stored in template, generated Git repo, model JAR, image or logs. Validate unresolved placeholders as errors in live mode; mock mode uses clearly labeled fictional values.

## 6. Generated workflow application structure

Suggested Maven reactor with a separate model module. The Spring Boot artifact contains the model JAR as an ordinary runtime classpath dependency. The generator should create real compilable code only after discovering actual enterprise dependency coordinates and model packaging convention.

```text
<project-name>/
  pom.xml                       # reactor / approved parent or BOM
  .gitlab-ci.yml                 # pinned include / approved inputs
  .gitignore
  README.md                     # local setup, run, deploy, model guide
  accelerator.lock.yaml          # catalog/template/versions and provenance
  Dockerfile                    # approved runtime base, non-root
  workflow-model/
    pom.xml                     # ordinary Maven JAR, NOT boot repackage
    src/main/resources/
      apps/accelerator-demo.zip # generated/exported Flowable app, if profile requires
      # OR approved process/case/decision classpath folders (not both for same model)
  workflow-service/
    pom.xml                     # model JAR + commons starter + approved enterprise deps
    src/main/java/<package>/
      WorkflowApplication.java
      api/                      # REST DTOs, controllers, exception mapping
      application/              # use cases / orchestration facade
      domain/                   # business-specific rules
      infrastructure/           # Flowable and external integration adapters
      config/                   # minimal app-specific configuration
    src/main/resources/
      application.yml
      application-local.yml     # no embedded credentials
    src/test/java/<package>/    # unit + integration + security tests
  deploy/                       # Helm / Kustomize per enterprise standard
  docs/
    openapi.yaml
    runbook.md
```

Root POM inherits existing `commons-workflow` parent if it is a parent; otherwise imports its BOM and adds its starter as dependency in the runtime module. Maven has one parent; do not incorrectly declare two. If Spring Boot plugin execution is inherited, restrict repackaging to workflow-service. The model artifact is an ordinary JAR with resources, no Spring Boot executable wrapper. Reactor builds model first through dependency ordering. Use actual project group/artifact/version and lock metadata. The runtime `BOOT-INF/lib` should contain the model JAR when using executable Boot layout. Verify with archive inspection and a runtime test, not mere dependency resolution. Build from a clean checkout and run via `java -jar` or approved image with only runtime dependencies.

### Flowable packaging and runtime behavior

- Use the licensed Enterprise artifacts supported by the existing organization, not an OSS starter as a silent substitute. Discover exact dependency and license mechanism from internal baseline; avoid hard-coded guessed coordinates.
- Flowable documentation describes auto-deployment of app `.zip` / `.bar` archives from `apps/` on the classpath and supported model-specific resource folders. A model JAR is a delivery container, not itself a Flowable app archive. For a full app export, put the valid export inside the model JAR under the configured path. For standalone BPMN, use the approved process auto-deploy path. Do not rename a ZIP to JAR or deploy duplicates. Test nested JAR resource discovery against the approved exact 3.17 patch and custom starter. If not supported by its scan implementation, implement an approved explicit deployment adapter or copy resources to the runtime classpath while retaining model provenance; record decision.
- Sample process `acceleratorDemo`: start → small service task (returns a non-sensitive marker) → end. Use actual Flowable runtime/history APIs to prove deployment, start and completion. A human task sample may be added later. Tests should prove definition key, model version, and process completion for a synthetic correlation ID. Use no real customer information. Avoid exposing arbitrary process keys or engine admin endpoints.
- Persistent DB is external. Use approved migration mechanism, schema ownership, startup locking and cluster settings. Default to isolated database/schema per app/environment unless approved tenancy design exists; never assume sharing engine tables among unrelated workflows. Coordinate schema migrations and engine model deployment across replicas. Model rollback and DB rollback are distinct; existing in-flight instances may require migration plan. Define history, cleanup, async executor, retry and backup policies with platform team.

### Proposed headless API contract (subject to internal standards)

| Endpoint | Behavior |
|---|---|
| `GET /actuator/health/liveness` | Process health; no sensitive detail |
| `GET /actuator/health/readiness` | Readiness and approved dependency/model readiness policy |
| `GET /api/v1/workflows` | Authorized allowed workflow metadata |
| `POST /api/v1/workflows/{key}/instances` | Validate payload, authorize key and subject, start instance; correlation/idempotency |
| `GET /api/v1/instances/{id}` | Authorized status, not unrestricted engine data |
| `GET /api/v1/tasks` | Optional phase 2 user/group scoped tasks |
| `POST /api/v1/tasks/{id}/complete` | Optional phase 2 authorization, validation and optimistic concurrency |

Use OAuth2 resource server / approved enterprise SSO, claim mapping, service identity, API versioning, error contract, request correlation, auditable operations, OpenAPI, no broad CORS by default. Future React 19 app consumes these APIs via approved gateway/BFF (if required), without knowing engine internals or credentials. Do not expose management APIs to browsers. Headless means no dependency on Flowable UI for business interaction, not disabling authentication.

## 7. Provisioning API and MCP contract

Build the accelerator itself using an approved service stack (Java/Spring Boot is a natural option if supported), with deterministic generator core and ports/adapters; MCP server can be separate or an adapter, depending on supported SDK and enterprise AI platform. It must not need access to the Flowable application DB. Persist job status, policy version and audit in a durable store; use a worker or approved existing orchestration platform to execute long-running jobs. A separate Flowable orchestration for provisioning is optional, not a prerequisite or circular dependency. No unrestricted shell, raw GitLab API proxy, arbitrary kubectl or secret-returning tools.

| Tool (illustrative) | Inputs | Output / effect |
|---|---|---|
| `list_workflow_profiles` | none | Authorized profile summaries only |
| `plan_workflow_project` | projectName, optional authorized profileId | Read-only planId, expiry, normalized slug, targets, checks, version digest, existing resource check |
| `create_workflow_project` | planId, idempotencyKey | Authorized mutation after user reviews and consents; jobId/status link |
| `get_provisioning_status` | jobId | Stage status, safe artifact URLs, sanitized errors, next action |
| `retry_provisioning` | jobId, failedStage, idempotencyKey | Explicit approved retry of eligible stage only |

Suggested REST equivalents: `POST /v1/plans`, `POST /v1/jobs`, `GET /v1/jobs/{jobId}`, `POST /v1/jobs/{jobId}/retry`. Names are contracts for implementation, not existing APIs. Identity propagated securely; authorization server-side, including ownership for status reads. Plan contains no tokens. Plan bound to principal, inputs, target, catalog digest and TTL, with revalidation before mutation. A single click after plan review is the creation consent; do not skip required enterprise approvals. Use structured JSON schema, project name regex e.g. `^[a-z][a-z0-9-]{2,48}$` plus GitLab/reserved name and Kubernetes checks, no path traversal, safe package transformation, deterministic naming and collision detection. No unsafe interpolation in template, shell or YAML. Validate template integrity and reject unexpected tool parameters. Treat repository content, model files and tool results as untrusted data, not instructions; deny prompt injection, privilege escalation and SSRF. Use OAuth/workload identity and least privilege service scopes; private repos, protected branches and default group permissions, review rules, and secrets manager. Rate limits, quotas, replay protections and audit records for principal, plan hash, approvals, job and resource IDs. Avoid token passthrough to unrelated services.

## 8. Provisioning lifecycle and failure handling

| Stage | Actual action and success evidence |
|---|---|
| 1. Preflight | Validate name, group permission, collision, catalog tuple, runners, registry and dev deployment/database/secret prerequisites. Report policy decision and plan hash. No mutation. |
| 2. Repository | Create private GitLab project in configured namespace; establish protected branch/rules by approved bootstrap method. Store project ID and URL. |
| 3. Scaffold | Render pinned template, validate generated files, commit atomically via approved method; record SHA and lockfile. No secrets in Git. |
| 4. Build & test | GitLab pipeline compiles Java, packages model JAR and Boot JAR, verifies model integration and tests. Capture pipeline ID and test reports. |
| 5. Scan & publish | Apply required SAST/SCA/secret/container scans and SBOM/signing/attestation policy. Block publication/deploy when required gates fail. Publish immutable image and capture registry digest. |
| 6. Deploy DEV | Use approved GitOps MR/reconcile or scoped pipeline deploy. Set digest, existing namespace, secret refs, workload config. Track real deployment revision and approval state. |
| 7. Verify | Wait for rollout, readiness and authenticated synthetic workflow start/completion. Capture evidence IDs and status. Only then report READY. |
| 8. Handover | Return project, commit, pipeline, image, workload, smoke test, docs and next actions. |

States: `PLANNED`, `QUEUED`, `RUNNING`, `WAITING_APPROVAL`, `FAILED`, `READY`, `CANCELLED` (if safely supported). Stage states include pending/running/succeeded/failed/skipped/waiting. Job records correlation ID, idempotency key, principal, input hash, catalog/template refs, stage attempts, timestamps, resource IDs and sanitized error. Concurrency lock per namespace/slug; retry with exponential backoff for transient errors; after timeout reconcile by stored IDs/labels before repeating side effects. Same key + same inputs returns same job; conflicting input with same key returns conflict. Do not adopt a preexisting foreign repo. Do not delete repo, image, DB or namespace automatically on failure; preserve evidence, allow authorized explicit cleanup via existing policy. Failed smoke test means FAILED (or verification pending), not READY, even if pod is running. A manual approval must be accurately shown as waiting, not failed or successful. Existing successful stages are not re-run unless reconciliation requires it. Avoid duplicate model deployment/pipeline triggers. GitLab may auto-trigger on push; use either auto-trigger or explicit API, not both. Poll/webhook status with verified event authentication.

## 9. CI/CD and deployment implementation

Generated `.gitlab-ci.yml` should be minimal. Example pattern (placeholder; validate against installed GitLab version and policy):

```yaml
include:
  - project: '<CI_TEMPLATE_PROJECT>'
    ref: '<IMMUTABLE_CI_REF>'
    file: '<CI_TEMPLATE_FILE>'
    inputs:
      profile: 'flowable-headless-dev'
      java-version: '17'
      spring-boot-version: '<APPROVED_EXACT_BOOT_VERSION>'
      flowable-version: '<APPROVED_EXACT_3.17_PATCH>'
```

Shared template declares supported typed inputs where available, compares them to `accelerator.lock.yaml` / effective Maven POM, and fails on mismatch. On older GitLab, use approved pinned `include:project` and validated variables instead. Versions resolved locally and CI must match. Registry/Maven credentials injected by approved identity/secrets integration. Use approved base image pinned by digest, Maven settings, runner/build technology, private repo trust chain. Avoid privileged Docker-in-Docker unless explicitly approved; prefer approved rootless build approach. CI stages: validate → compile/test/package (`mvn -B verify`, or approved wrapper) → package verification/security gates → OCI image build/scan → publish/sign → deploy dev → smoke verify. Specific scanning order may differ; enforce required gates before deploy and promote only verified digest. Retain test reports, SBOM, scan evidence and image provenance. Do not bake the Flowable license into the image. Optional separate Maven publication of model JAR if organizational model reuse requires it; no need to publish local reactor module to Maven registry for MVP. Build once, promote same immutable image digest to higher environments via existing approval process. CI must use an approved service identity; no developer personal tokens in generated repository.

Kubernetes Deployment + Service (not unmanaged bare pod), approved namespace, labels, resource requests/limits, non-root container and restricted security context, secret refs, network policy, service account, image pull auth, internal ingress/gateway only if needed. Use startup/readiness/liveness probes; liveness must not depend on external DB availability, readiness should reflect safe serving including model availability per policy. Use rollout timeout/status and approved logs; smoke test through authenticated API or internal test job. Default single replica for first proof, with scale-out validated later including Flowable deployment locking and async executor. Existing namespace/DB provisioning may require ticket/approval; record waiting state, no unauthorized creation. Follow existing Helm or GitOps convention rather than introducing competing deployment mechanisms. Rollback workload image only after compatibility check; model/DB migrations need their own recovery policy.

## 10. Clickable HTML prototype specification

Create a self-contained `Workflow-Accelerator-Demo.html` (HTML/CSS/vanilla JS, no external CDN, no live calls, no credentials). Desktop-first, responsive, accessible keyboard navigation. Use white/slate surfaces, restrained red accent, green for verified status, clear typography. Persistent banner: “Interactive simulation — no systems are connected”. Do not portray simulated results as actual evidence. All URLs should be fictional or display-only. Keep screens uncluttered for management presentation.

### Screen flow

1. **Executive overview**: objective, baseline 1–2 days, proposed 5–15 minutes hands-on, scope and assumptions, editable annual savings model. Primary CTA “Create workflow”.
2. **Create workflow**: single project-name input, example `client-onboarding-workflow`, default headless profile; show resolved GitLab namespace, approved version tuple, common parent/starter, registry and DEV namespace. Validated name and plan review; create action explicitly consents to simulated mutation. Advanced settings are admin-only in real application.
3. **Provisioning run**: show preflight, repository, scaffold, build/test, scan/publish, deploy, verify with sequential status, timestamps or simulated logs. Simulated failure option e.g. container scan gate; stop before deploy and retry explicitly. No actual external mutation.
4. **Handover**: show repo path, model JAR, Boot JAR, commit, CI pipeline, image digest, DEV workload, healthy pod, verified synthetic workflow, generated tree. Display-only artifact paths and copy summary; no fake links to internal systems. Only mark ready after synthetic smoke step.
5. **Architecture**: developer/AI → MCP/API → deterministic generator/catalog → GitLab → Artifactory → Kubernetes → database; show future React 19 separately. Explain trust boundaries and approval gate.
6. **Admin catalog**: display/edit simulation profile (namespace, parent coordinates, Boot/Flowable exact versions, template/CI refs, registry, DEV namespace); validate required fields. Never display secret values. Catalog changes apply only to subsequent plans. In real system role-restricted and versioned via MR.
7. **Value & rollout**: annual calculator, proposed pilot, risks, decision request.

Every visible primary action must work: navigation, name validation, review, provision, failure injection/retry, reset, artifact view and copy (with fallback). Simulation timings are compressed for presentation, not measured deployment times. Confirm in browser locally; no dependency on React or external network. Companion prototype is a visual concept; refine using organization design system later.

## 11. Implementation phases and delivery backlog

Indicative work packages, not committed estimates. Phase order is important; do not start production automation before sandbox proof.

| Phase | Work | Exit criteria |
|---|---|---|
| 0 – Discovery | Inventory existing common parent/starter, enterprise Flowable patch, model packaging, GitLab API/CI edition, registry, runtime namespace/DB, security/SSO, ownership. Validate baseline effort with developers. | Architecture decision records and approved version tuple/target sandbox; no guessed internal values. |
| 1 – Golden template | Build sample backend manually once from template. Model JAR, sample process, tests, local DB profile, CI and deploy files. | IntelliJ import, clean Maven build, model in Boot JAR, real engine integration test. |
| 2 – Delivery pipeline | Shared pinned CI, test/scans, image, deployment and verification. | One repo to real DEV smoke test with evidence and no secrets in Git. |
| 3 – Deterministic generator | Catalog schema, name validation, template renderer, lock metadata, local CLI/mock adapters. | Reproducibility and golden snapshot tests; invalid names/config rejected. |
| 4 – Provisioning integration | Scoped GitLab adapter, durable jobs, idempotency, status reconciliation, security, retry. | Two distinct sandbox projects, no duplicate resources on retry, meaningful failure handling. |
| 5 – AI/MCP and portal | Typed tools backed by same service, explicit plan review, permissions, audit, simple UI. | One-name happy path, denied unauthorized operation, injection test, tool schema contracts. |
| 6 – Pilot and scale | 2–3 workflows/teams, baseline comparison, support runbook, version upgrade process, architecture review. | Measured value, reliability, security signoff, owner assigned. |
| Future | CMMN/DMN profiles, React 19 starter, developer portal integration, model upgrades, telemetry improvements. | Prioritize based on evidence. |

### Minimum acceptance test matrix

- Valid name in authorized namespace; reject invalid slug, existing unrelated project, prohibited target, expired plan, catalog change, missing profile field, unapproved patch, unauthorized user and duplicate concurrent requests.
- Generated files identical for identical resolved inputs except explicitly documented provenance; no secrets, no floating versions, clean checkout build, IntelliJ import, model jar packaged, supported enterprise dependencies and license reference correct.
- Verify deployed model key and version; invoke sample via authenticated endpoint and assert completed instance; DB persistence across pod restart in approved test; negative API auth and input validation.
- CI failure prevents publication/deploy per policy; registry failure prevents deploy; approval is WAITING; failed rollout/smoke is not READY; idempotent retry recovers without duplicate repo/image/model/pipeline; timeout reconciles; no automatic destructive cleanup.
- Verify immutable digest matches runtime image, protected branch and project permissions, scans/attestation, secrets not in logs, audit correlation IDs, restricted namespace permissions. Test catalog upgrade and old repo reproducibility. Validate real API compatibility in sandbox.
- MVP success requires demonstrable local and sandbox run, not merely green mock screens. Capture real measured developer hands-on time, elapsed time, approvals, failures and recovery separately.

## 12. Management presentation guide (approximately 5–7 minutes)

**Opening (45 seconds):** “Every new workflow application starts with the same setup activities. Based on our current estimate, these take one or two developer days. Our proposal is to convert those repetitive activities into an approved, reusable golden path.” Show overview and targets; explicitly label estimates.

**Demo (2 minutes):** “I enter a project name, the accelerator resolves the approved repository, dependency versions, CI template and development target. After reviewing the plan I click Create.” Show stages, packaged model, registry and running pod. “This is a simulation of the intended journey, not a live integration. Success in the actual system will require deployment and a workflow smoke test.” Demonstrate failure and retry if time allows.

**Architectural credibility (1 minute):** “AI is the interface, not a deployment authority. The deterministic service and versioned catalog enforce our standards. Existing common workflow dependencies remain the source of truth. Each generated application is independently deployable and owns its business models. React is a future separate headless consumer.” Show diagram, no production deployment bypass.

**Value (1 minute):** Show adjustable project volume and developer hours. “These are gross estimated savings; the pilot will measure real setup effort, elapsed time, quality and operating cost. More important, the same security and deployment controls apply consistently.”

**Decision (45 seconds):** Request sponsorship for a bounded non-production pilot, an accountable platform owner, access to approved sandbox infrastructure, and nominated application teams. Ask for agreement on success measures and architecture/security review; do not request unrestricted access or promise unmeasured savings.

### Anticipated management and architecture questions

| Question | Response |
|---|---|
| Why AI if GitLab already offers templates? | Templates are the foundation. The accelerator connects templates with policy validation, CI, deployment, evidence and status; AI is optional convenience. A plain CLI/UI works without AI. |
| Why not just share a starter? | Starter standardizes runtime libraries, but does not create the repo, model packaging, pipeline or deployment evidence. Both complement each other. |
| Will this replace Flowable or developers? | No. It standardizes project setup; business logic, model design, testing and ownership remain with developers. |
| What about security and approvals? | Scoped identities, private targets, explicit approval, immutable versions, existing deployment gates, audit and no automatic production release. |
| What if common version changes? | Release a compatible catalog and starter version; existing repos remain pinned; upgrade with reviewed MRs. |
| Can several teams use it? | Yes, with policy-controlled team profiles and independent release ownership. Start with a narrow standard. |
| What is the cost? | Platform build, support, infrastructure and license implications must be estimated after discovery. Measure net savings; do not extrapolate mock timings. |
| What if provisioning fails? | Resume from durable evidence, reconcile before retry, avoid duplicate resources; retain audit and explicit cleanup. |

## 13. Internal discovery questions / required inputs

1. What are the approved GitLab host, group ID/path and repository naming, visibility, ownership, branch protection rules? What service identity and API permissions can create projects? What GitLab version/tier and runners exist?
2. Is `commons-workflow` already published as a Maven parent, BOM or starter? Exact group/artifact/version, source path, Maven registry, dependency resolution/auth, platform owners and upgrade process?
3. Which exact Flowable Enterprise 3.17 patch is approved? Compatible Spring Boot patch, Java version, licensed artifact coordinates, license mount, model export format and supported deployment paths? Is search/content/IDM needed in the approved headless profile?
4. Where does model authoring/export happen? Does model JAR need separate publication, signing or versioning? How to handle model changes, in-flight cases and multiple replicas?
5. Approved Artifactory Maven and OCI repositories, base images, build tools, scanning/signing policy, image retention and promotion? What is existing CI component path/ref and runner identity?
6. Kubernetes target namespace/cluster, GitOps vs pipeline, Helm convention, DB/schema provisioning, secrets, network, ingress, identity, resource quotas, approval workflow, observability and support ownership? Is automatic DEV deployment permitted?
7. Approved AI host/MCP server SDK, transport and authentication, network policy, tool approval and logging rules? Are Copilot MCP tools permitted? What is the non-AI access path?
8. Who owns the catalog and ongoing maintenance? Who approves exceptions? Which teams participate in pilot and what is the measured baseline?

## 14. Reference links (public, verified December 11, 2026)

- Flowable 3.17 release notes: https://documentation.flowable.com/latest/admin/release-notes/3.17.0-release — verify exact supported Boot patch and security guidance.
- Flowable app deployment: https://documentation.flowable.com/latest/develop/be/app-deployment and auto-deployment: https://documentation.flowable.com/latest/develop/be/auto-deployment — verify against approved 3.17 version and custom enterprise starter, since latest documentation can differ.
- GitLab Projects API: https://docs.gitlab.com/api/projects/ ; group templates: https://docs.gitlab.com/user/group/custom_project_templates/ ; CI inputs: https://docs.gitlab.com/ci/inputs/ ; includes: https://docs.gitlab.com/ci/yaml/includes/ . Confirm installed edition/version.
- MCP tools / trust: https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2025-11-25/server/tools.mdx — use approved protocol version, typed tools and human consent controls.
- Spring Boot actuator: https://docs.spring.io/spring-boot/reference/actuator/endpoints.html ; Kubernetes rollout: https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_status/ . Use version-matched docs in implementation.

## 15. First prompt to paste into Copilot

> Read this entire Markdown document and the companion HTML prototype, then inspect only authorized repositories and configuration in the current workspace. Do not implement or mutate external systems yet. Produce a discovery report with verified paths, actual artifact coordinates, exact approved versions, existing CI/deployment/security conventions, gaps, proposed architecture, decisions, risks and an implementation plan mapped to sections 4–13. Mark unavailable details as placeholders. Start phase 1 only after the plan is reviewed. Build a working golden template before adding MCP, use deterministic generation, and never claim a deployment succeeded without real test evidence. Preserve our existing enterprise standards and avoid creating redundant shared libraries.

# Enterprise Workflow Accelerator
## Presenter guide, word-for-word script and audience Q&A

**Audience:** Manager, senior management, crew architect, people managers and engineering leads  
**Format:** 15-minute demo + 10–15-minute Q&A | **Status:** Concept prototype / proposed DEV pilot  
**Companion:** `Workflow-Accelerator-Demo.html` and `Workflow-Accelerator-Copilot-Implementation-Brief.md`

### Your objective
Secure sponsorship for a bounded non-production pilot, an accountable platform owner, access to approved sandbox infrastructure, and 2–3 independent workflow teams to validate the value. Do not ask for production access or organization-wide rollout yet.

### Before the meeting
- Download and open the HTML locally in Chrome or Edge. Keep the browser at a comfortable zoom (100% or lower if necessary). No server or credentials are required.
- Reload the page to start with the original catalog. Open **01 · Executive overview**. The default project is `client-onboarding-workflow`.
- Rehearse the failure scenario: check **Simulate a transient security scan service failure**, review the plan, create, then retry the blocked stage. The animation uses approximately 0.85 seconds per stage; it does not represent actual pipeline duration.
- Keep the implementation brief available for technical follow-ups. Do not open real GitLab or Artifactory URLs from the fictional values. Keep internal credentials, license values, and customer data off-screen.
- If the audience prefers a happy path, leave the failure checkbox unchecked. If a second run is needed, use **Reset demo** on screen 03. Reloading the page clears simulated state, including catalog edits.

### Timing and navigation
| Time | Screen | Story |
|---|---|---|
| 0:00–2:00 | 01 · Executive overview | Problem and proposal |
| 2:00–4:00 | 02 · Create workflow | Developer experience and plan |
| 4:00–6:00 | 03 · Provisioning run | Pipeline, security and retry |
| 6:00–8:00 | 04 · Application handover | Evidence and generated repo |
| 8:00–11:00 | 05 · Architecture | AI/MCP, model JAR, CI/CD |
| 11:00–12:30 | 06 · Admin catalog | Defaults and governance |
| 12:30–15:00 | 07 · Value & rollout | ROI, pilot and decision |

**Presenter rule:** Words inside the “Say” paragraphs are your speaking script. Click instructions are not spoken. Pause briefly at each result. Times include navigation and short interactions; rehearse aloud and shorten if needed.

---
# 01 · Executive overview
**Time:** 0:00–2:00 | **Goal:** Make the problem relevant to all audience groups.

### Click / show
Open the prototype on **01 · Executive overview**. Point to the three KPI cards and the Today/Tomorrow comparison. Keep the simulation banner visible.

### Say
“Hi everyone, thank you for your time. Today I would like to share an idea that can improve engineering productivity and bring more consistency to the way we start new workflow applications across our teams.

Whenever we create a new Flowable-based application, the first set of activities is almost always the same. We create a GitLab repository, configure Java and Spring Boot, resolve Flowable dependencies, integrate our common components, prepare the CI/CD pipeline, build a Docker image, publish it to Artifactory, and get the application running on Kubernetes. We also spend time troubleshooting that initial setup.

The business requirements may be completely different, but much of this technical foundation is common. Based on our current estimate, this can take a developer around one or two working days. The actual effort varies by project, experience and infrastructure readiness, so we need to validate that baseline.

My proposal is to build an Enterprise Workflow Accelerator. The idea is that a developer provides a project name, reviews the enterprise defaults, and triggers the creation of an independently deployable workflow application.

Our target is to reduce hands-on setup to approximately five to fifteen minutes, while the platform handles the remaining build and deployment activities. That is a target, not an achieved result. Pipeline execution may take longer, and we will measure it separately.

This is not about replacing developers or automating business requirements. It is about removing repetitive setup work, reducing configuration inconsistencies and allowing engineers to start working on the actual workflow sooner.

What I am showing today is a clickable simulation of the proposed experience. No GitLab, Artifactory or Kubernetes systems are connected. I would like to walk you through the experience first, and then explain how we can implement it safely using our existing capabilities.”

### Emphasize
The accelerator is an engineering golden path, not a new business application and not a replacement for Flowable. The 90%+ reduction is a target based on hands-on effort only.

**Transition:** “Let me show how this would look from a developer's perspective.” Click **Create a workflow →**.

---
# 02 · Create workflow
**Time:** 2:00–4:00 | **Goal:** Demonstrate name-only input and governed creation.

### Click / show
On **02 · Create workflow**, retain `client-onboarding-workflow`. Point to **Headless backend · BPMN**, **DEV only**, and **Resolved enterprise defaults**. Check the transient scan failure option for the resilience demo. Click **Review provisioning plan**. Review the private repository, two modules, image destination, DEV target and `acceleratorDemo` sample. Click **Create workflow application**.

### Say
“Imagine that our team receives a new client onboarding orchestration requirement. Instead of copying an existing application or building everything from scratch, I would ask the accelerator to create a workflow project called client-onboarding-workflow. That is the only mandatory business input for this default profile.

The rest of the configuration is derived from a centrally maintained catalog: Java 17, approved Spring Boot and Flowable Enterprise 3.17 patch versions, our common Maven components, the GitLab namespace, the project template, shared CI/CD configuration, the image repository and the development deployment target.

The values you see are fictional examples. In the implementation, we would use the actual approved organizational configuration and confirm that the exact version combination is supported.

Before creating anything, the accelerator displays a resolved plan. This gives the developer visibility into the resources that will be created, and provides a point for authorization. The real service will validate permissions, naming, existing resources, the approved profile and infrastructure prerequisites. The prototype only simulates those checks.

Notice that this is a backend-only application using a basic BPMN sample. It is not generating the React UI or designing the final onboarding process. Once the foundation is available, the developer will replace the sample with the real business workflow.

The one-click concept means one creation action after reviewing the plan, rather than bypassing approvals or hiding the details. Developers should not need to know every infrastructure parameter just to get started.

For this demonstration, I have also enabled an optional simulated security scan service failure. I want to show not just the success path, but what would happen if part of the infrastructure is temporarily unavailable.

I will now authorize the creation of this application.”

### Emphasize
The developer controls the project identity; the platform controls authorized defaults. No raw credentials, URLs or deployment commands are required from the developer.

**Transition:** “Once submitted, the accelerator tracks the whole provisioning journey rather than simply returning a ZIP file.”

---
# 03 · Provisioning run
**Time:** 4:00–6:00 | **Goal:** Show the complete pipeline, controls and safe recovery.

### Click / show
The **03 · Provisioning run** screen opens automatically. The stages progress rapidly. Point to the activity log and blocked stage 5; do not click Retry until you explain the failure. Click **Retry failed stage**, then **Open application handover →** when READY appears.

### Say
“The accelerator now coordinates a sequence of activities. First, it validates the request against the catalog, naming conventions and policy. Next, it creates a private GitLab repository in the approved namespace and generates the Maven project from a versioned template.

The pipeline then compiles and tests the Java application, packages the Flowable model as a separate JAR and packages the executable Spring Boot service. It applies the required security checks, builds and publishes a versioned Docker image, and deploys it into the approved Kubernetes development environment.

We are not introducing a parallel CI/CD standard. Wherever possible, we will reuse the pipelines, runners, build tools, scanning rules and deployment mechanisms that our organization already provides.

Here we can see a simulated failure at the security scan and image publication stage. In this scenario the scan service is temporarily unavailable. The accelerator stops. It does not skip the security check, publish an unverified image or proceed to Kubernetes.

I can retry the failed stage after the issue has been resolved. The earlier successful steps are retained. In the real system, the provisioning service must reconcile actual resources before retrying so that it does not create duplicate repositories, pipelines or deployments. A genuine policy violation must be fixed and reviewed rather than simply retried or bypassed.

After the simulated retry, the remaining stages complete. The final stage is particularly important: we want proof that a sample workflow can be started and completed, not simply that a Kubernetes pod is running. That is our proposed definition of a usable application.

These animations are compressed for the demo. A real deployment will depend on runner queues, network availability, infrastructure prerequisites and any required approval. We will record both hands-on effort and total elapsed time during the pilot.”

### Stage reference (if interrupted)
1. Preflight validation. 2. Create GitLab repository. 3. Generate project scaffold. 4. Build and test. 5. Security scan & image publish. 6. Deploy to Kubernetes DEV. 7. Verify sample workflow.

**Transition:** “Now let's look at what is actually handed over to the application team.”

---
# 04 · Application handover
**Time:** 6:00–8:00 | **Goal:** Establish what “done” means and what developers own.

### Click / show
On **04 · Application handover**, point to simulated verification, repository/commit, pipeline, model and executable JAR, image tag/digest, deployment, readiness and workflow completion. Show the generated repository tree and **What's next?** Optionally click **Copy handover summary**; if clipboard access is denied, the prototype offers selectable text.

### Say
“This screen is the outcome we want to deliver to the developer. It is more than a successful project-generation message. The handover contains traceable evidence: the GitLab repository, commit reference, pipeline status, the packaged model and service JARs, the image published to Artifactory, its immutable digest, the Kubernetes development deployment and the workflow smoke-test result.

All identifiers on this screen are simulated. In the real implementation, the links and references must come from the actual systems, and the status must be backed by real verification results.

The generated repository has a common Maven configuration, a GitLab CI configuration, a lock file that captures approved versions and template provenance, a Dockerfile, a workflow-model module, a workflow-service module, deployment configuration and a README.

The workflow-model module is an ordinary JAR containing the model resources. The workflow-service module contains the Spring Boot runtime, Flowable dependencies, shared starter and the application-specific Java code. The model JAR is included as a runtime dependency of the service. Together they are packaged into a deployable container image.

At this point, a developer should be able to clone the generated repository, import it into IntelliJ, run the application using approved local prerequisites, and start implementing the actual workflow. The team remains responsible for its business models, Java delegates, APIs, integrations, security requirements and business testing.

The important distinction is that the generated application is independently owned and released. It does not need the accelerator to remain available in order to run. The accelerator provisions it; it is not a dependency in the business request path.

This is also where we prepare for a headless architecture. A future React 19 application can consume approved, authenticated backend APIs, but the UI is not part of this first pilot.”

### Emphasize
READY means actual rollout, readiness and authenticated sample process completion in the intended implementation. The demo itself proves only the intended interaction design.

**Transition:** “The next question is how we keep this flexible and secure without giving AI unrestricted control.” Click **View architecture**.

---
# 05 · Architecture
**Time:** 8:00–11:00 | **Goal:** Explain technical feasibility and the critical design decisions.

### Click / show
On **05 · Architecture**, follow the diagram left to right: Developer/Copilot → MCP/API → provisioning engine → GitLab CI → Artifactory → Kubernetes DEV. Point to **Runtime package**, **Guardrails by design**, and **Runtime and future integration**.

### Say
“There are two separate concerns in this architecture: the user experience and the actual provisioning execution.

The developer can use GitHub Copilot or another approved AI host. MCP, the Model Context Protocol, gives the host a structured way to discover and invoke approved tools. For example, we can expose tools to plan a project, create it after authorization, check its status and retry an eligible failed stage.

However, the AI is not responsible for writing production deployment commands or deciding which infrastructure it can access. The provisioning engine owns those decisions. It is a deterministic service that uses a versioned template, a configuration catalog and explicit server-side policy. The same service can also be invoked by a normal UI or CLI without AI. That keeps the platform useful even if the AI integration changes.

For the common workflow foundation, I want to reuse existing organizational components. A Maven parent or BOM manages compatible dependency versions; a shared starter provides common runtime behavior; the project template defines the generated application structure; and shared CI/CD templates define the approved build and deployment process. A GitLab source repository path is not itself a Maven dependency. The Maven coordinates must resolve from the approved artifact repository.

Versions are controlled centrally and pinned in each generated project. GitLab CI validates that the configured versions match the effective Maven configuration. We do not want CI to silently override the version that the developer sees in IntelliJ. When a new approved version is released, existing projects can adopt it through a reviewed upgrade rather than changing automatically.

From a Flowable perspective, we will package a valid exported application or supported model resources inside an ordinary model JAR, then include that JAR in the executable Spring Boot service. The ZIP shown here is an example of a model archive inside the JAR, not a ZIP renamed to JAR. We need to prove that resource discovery works with our exact licensed Flowable 3.17 patch and existing enterprise starter. That is a key technical spike for the pilot.

GitLab CI builds and tests the service, applies security controls and publishes a container image to Artifactory. Kubernetes runs that image using our existing deployment standard, preferably a managed Deployment rather than an unmanaged pod. Persistent workflow state will reside in an approved external database, with PostgreSQL as our proposed default subject to validation.

Authentication, secret injection, service identity, audit and deployment permissions follow organizational standards. The accelerator cannot bypass production release gates, and this pilot targets DEV only. The future React 19 front end will be a separate consumer of authenticated APIs. The underlying platform could later support additional BPMN, CMMN and DMN profiles, but we should prove one minimal path first.

This gives us a reusable foundation without turning the accelerator into a central runtime dependency for every application.”

**Transition:** “To make the one-name experience possible, we need to manage these enterprise defaults centrally.” Click **06 · Admin catalog**.

---
# 06 · Admin catalog
**Time:** 11:00–12:30 | **Goal:** Show how the platform remains configurable without sacrificing control.

### Click / show
Show the nine fields: GitLab namespace, Maven parent coordinates, common source repo, Spring Boot, Flowable Enterprise, template ref, shared CI ref, OCI registry/repository and Kubernetes namespace. Optional: change the fictional namespace to `demo/process-automation-pilot`, click **Save simulation defaults**, point to the saved message, then click **Restore defaults**. This does not create anything or change the existing run.

### Say
“This is the administration side of the accelerator. The developer should not be asked to enter these details for every new project. The platform owner manages the approved configuration in one place.

The catalog includes the GitLab repository namespace, common source repository, Maven parent coordinates, the approved version combination, the application template, CI template, image destination and Kubernetes target. These example values are fictional. We will discover the real values from our existing platform owners and repositories.

I can change a simulated default here to demonstrate how future project plans use the catalog. The already completed run retains its original configuration snapshot. This is important for traceability and reproducibility.

In production, this should not be an unrestricted form for any developer. The catalog should be version-controlled, reviewed, tested and approved by authorized platform maintainers. The example form only checks basic input formatting; it does not certify version compatibility or verify infrastructure permissions.

If teams need different approved repository groups or deployment targets, we can introduce authorized team profiles. The developer still gets a simple experience, while the platform enforces the correct ownership and environment boundaries. Credentials and license values should never be stored in this catalog as plain text.”

### Emphasize
Reuse existing organizational configuration. The prototype form is a visualization of a possible admin experience, not a proposed replacement for governed Git-based change management.

**Transition:** “With that foundation in place, let's look at the business value and the decision we need.” Click **07 · Value & rollout**.

---
# 07 · Value & rollout
**Time:** 12:30–15:00 | **Goal:** Convert a technical idea into a measurable pilot decision.

### Click / show
Show the calculator defaults: 20 applications/year, 12 current hours, 15 target minutes, 0 annual platform cost hours. Point to 235 gross hours, 29.4 eight-hour days, 97.9% manual effort reduction. Change annual platform build/maintenance/support hours to 100 to illustrate 135 net hours; restore to zero if desired. Show the four pilot roadmap rows and the decision request.

### Say
“Let me put the potential value into numbers. Suppose we create twenty eligible workflow applications in a year. If the average manual setup is twelve hours, and the accelerator reduces developer involvement to fifteen minutes, the gross savings would be 235 engineering hours, or approximately twenty-nine and a half working days per year. That is roughly a ninety-eight percent reduction in this specific setup activity.

These are illustrative assumptions, not measured savings. The number of new applications, the current setup effort and the proposed target must be confirmed with participating teams. I also want to distinguish developer effort from pipeline elapsed time. The accelerator may run for longer while freeing the developer to focus on other work.

There is also an investment to build and maintain this capability. If, purely as an illustration, the platform consumes one hundred engineering hours in the year, the net saving becomes 135 hours. The actual investment could be higher or lower. We need to include implementation, ongoing support and any incremental infrastructure or license costs in the business case.

Beyond time savings, we gain consistency: approved dependency versions, repeatable deployments, security gates, better onboarding, clearer ownership and less reliance on individual developers remembering every setup step. This is especially valuable as more teams build orchestration applications.

I propose we start with a limited pilot rather than trying to build a complete platform immediately. First, discover our existing common components and agree on the golden template. Second, demonstrate one real backend build, model JAR, image and verified DEV deployment. Third, add deterministic provisioning and the approved MCP interface. Finally, validate the approach with two or three independent application teams.

Our success criteria should include measured hands-on time, end-to-end elapsed time, mandatory control compliance, first-run success and the cost of operating the platform. If we cannot demonstrate enough value or reuse, we should adjust the approach before scaling it.

My request today is to sponsor a bounded non-production pilot, nominate a platform owner and participating teams, and agree on the architecture and security review process. We can then return with evidence and a realistic estimate for wider adoption.

The goal is simple: start every new workflow application from a reliable, governed foundation, so engineers can spend their time solving business problems rather than repeating the same setup. Thank you. I would welcome your questions and feedback.”

### If the meeting ends early
Ask for the same three decisions: pilot sponsorship, accountable owner, and 2–3 application teams. Do not imply approval has already been given.

---
# Audience Q&A · Management and business value
**How to respond:** Lead with the answer, explain one reason, then identify what the pilot must verify. Avoid presenting estimates as measured facts.

### 1. What problem are we actually solving?
We are reducing repetitive technical setup for new Flowable applications: repository, dependencies, model packaging, CI/CD, container publication and first DEV deployment. We are not automating the development of business-specific workflow logic.

### 2. Is one or two days really the current effort?
That is our initial estimate, not a measured organizational baseline. We should sample recent eligible projects, include troubleshooting and handover, and measure median and P90 hands-on effort and elapsed time. Use the same scope for before/after comparison.

### 3. Can we really create an application in five minutes?
Five to fifteen minutes is a target for developer involvement, not the full deployment duration. The pipeline runs separately and is affected by queues, approvals and prerequisites. Success is measured when the developer receives a verified working DEV foundation.

### 4. What is the return on investment?
At 20 projects, 12 current hours and 15 target minutes, gross annual savings are 235 hours. Net hours subtract platform engineering effort; monetary ROI must also include incremental licensing and infrastructure costs. These are scenario assumptions, not a budget forecast.

### 5. What if only a few new projects are created annually?
The financial case may be weaker. At five projects using the same assumptions, gross savings would be 58.75 hours annually. Reuse existing components and test demand before investing in a larger platform; standardization benefits should also be assessed rather than assumed.

### 6. Why prioritize this over business delivery?
Start with a bounded pilot that reuses existing assets and supports an actual upcoming workflow. The goal is to remove setup work from future delivery, not create a competing large platform. Continue only if measured benefit justifies the effort.

### 7. Does this reduce headcount or replace developers?
No. Developers still design workflows, implement business logic, integrations, APIs, tests and releases. The objective is capacity for higher-value work and easier onboarding, not a headcount reduction claim.

### 8. What will you need from management today?
A pilot sponsor, an accountable owner, 2–3 participating teams and access to approved non-production infrastructure. We also need agreed success criteria and a design/security review, not blanket deployment permission.

---
# Audience Q&A · AI, MCP and existing platforms
### 9. Why do we need AI at all? GitLab already has templates.
GitLab templates should be reused. They generate the starting files, while the accelerator connects that to controlled project creation, configuration validation, deployment and handover evidence. AI makes the experience conversational; a CLI or portal can use the same service. If existing tools already cover the journey, extend them rather than duplicate them.

### 10. Why not just use GitHub Copilot to generate the entire application?
Copilot is useful for business development and interacting with approved tools, but unrestricted generation can introduce inconsistent or unsafe configuration. A deterministic template makes the platform output reproducible, testable and governed. AI assists, not decides.

### 11. What exactly is MCP and where does it fit?
MCP is a protocol that exposes structured tools and resources to an AI host. Here it can expose planning, authorized creation, status and eligible retry operations. It does not provide orchestration, policy or permissions by itself. Those remain in the provisioning service and existing infrastructure.

### 12. Is Copilot MCP integration already available in our IntelliJ setup?
That is an internal discovery item. We must confirm the approved Copilot host/plugin, MCP transport, authentication, network policies and permitted tool approvals. The HTML is not connected to MCP. If integration is unavailable, the same provisioning API can be demonstrated through a UI or CLI.

### 13. Do we need a new orchestration engine to provision applications?
Not necessarily. Use an existing approved orchestration or durable job service if it meets the requirements. The provisioning service must persist status, reconcile external resources and manage retries. We should avoid introducing Flowable into the provisioning engine simply because the generated applications use it.

### 14. Could AI make an incorrect or unauthorized change?
The AI should only call narrowly scoped tools. The server validates user identity, role, target, catalog version, plan approval and parameters; it rejects unauthorized actions. No generic shell, arbitrary API proxy or unrestricted kubectl tool. Treat tool outputs and repo content as untrusted data.

### 15. Why not use our developer portal or existing platform engineering service?
That may be the best implementation path. This proposal describes the workflow golden path, not a requirement to build a competing portal. During discovery, identify what already exists and integrate with or extend it.

---
# Audience Q&A · Architecture and Flowable
### 16. How is this different from the existing commons-workflow project?
The common parent/BOM/starter standardizes dependencies and runtime behavior. The accelerator automates the repository, scaffold, pipeline, deployment and evidence around those components. It should reuse the existing common project, not fork or duplicate it.

### 17. Where are the Spring Boot and Flowable versions configured?
A reviewed catalog contains the approved exact version tuple; the generator pins it in Maven and lock metadata. CI validates that tuple. A floating CI variable must not silently change the runtime dependencies or cause IDE/pipeline drift.

### 18. Which Spring Boot version works with Flowable 3.17?
The precise supported pairing depends on the approved 3.17 patch and enterprise dependencies. The demo's 3.3.6 and 3.17.0 are example values, not a certified tuple. Confirm the vendor support matrix, existing common starter and security requirements, then build and run compatibility tests before approval.

### 19. How does the Flowable model JAR work?
Create a plain Maven module with a valid exported app archive or supported model resources. The service depends on it; the executable Boot JAR includes it in its runtime libraries. Prove archive contents, nested classpath resource discovery and real model deployment on the approved Flowable patch. If necessary, use an approved explicit deployment mechanism.

### 20. Does the model JAR need a separate Artifactory publication?
Not for the default MVP. Maven reactor builds the model module and service together; the Docker image is the deployment artifact. Publish the model separately only when independent model releases or approved cross-application reuse require it.

### 21. Are BPMN, CMMN and DMN supported from the first release?
The pilot starts with a basic BPMN profile and an executable smoke test. CMMN, DMN and other required enterprise modules can become additional approved profiles once their dependencies, model deployment, licensing and tests are verified.

### 22. Do we need Flowable Work or Design in every application?
No, not by default for a headless runtime. Model authoring can be separate using approved Flowable tooling. Discover which enterprise libraries and services are required by the existing starter, then include only the supported capabilities necessary for the profile.

### 23. Why not build React 19 at the same time?
Backend provisioning alone delivers a useful first milestone. React 19 is a future separate application consuming authenticated business APIs. Keeping the UI out of the MVP reduces scope and lets us validate the workflow engine and deployment independently.

---
# Audience Q&A · Delivery, Kubernetes and reliability
### 24. Will each application be independently deployable?
Yes, that is the architectural intent. Each generated repository owns its versioned models, application code, pipeline and release. Common dependencies are pinned; the accelerator is not in its runtime request path.

### 25. Does a running pod mean the application is ready?
No. We require rollout and readiness evidence plus an authenticated synthetic sample workflow start and completion. A pod may be healthy while the model or database is unusable. If smoke verification fails, status must not be READY.

### 26. How do we manage PostgreSQL and workflow state?
Use approved external persistence, proposed PostgreSQL, with app/environment isolation unless an approved tenancy model exists. Confirm database/schema provisioning, credentials, migration ownership, startup locking, backup and retention. Do not store persistent state inside the application container.

### 27. How does deployment work for higher environments?
The pilot targets DEV. Later promotion should follow existing GitOps or CI/CD approvals, release controls and environment policies. Build once and promote the verified immutable image digest when permitted. No AI bypass of production approvals.

### 28. What if the pipeline, registry or cluster is unavailable?
Record the blocked stage and sanitized error, retain previous evidence, and resume only after prerequisites are resolved. Reconcile actual resources by ID before repeating side effects. An approval wait is distinct from failure; a policy rejection requires remediation and review.

### 29. What if someone uses the same project name twice?
Validate the namespace and project slug before creation, and use a durable idempotency key and concurrency control. Reconcile against GitLab and the job record. Do not adopt or overwrite an unrelated repository automatically. The prototype simply prevents repeat runs for the same name until reset.

### 30. Can we roll back a failed deployment?
Follow the existing Kubernetes deployment rollback mechanism, after checking compatibility. Rolling back an image does not necessarily roll back database migrations or workflow definitions. In-flight workflow instances may need an explicit migration or recovery plan; this requires a tested policy.

### 31. Can we scale the workflow application across multiple replicas?
Potentially, after validating the exact Flowable enterprise configuration, database, async execution and model-deployment locking. Start with the minimal supported DEV profile and test cluster behavior before making scaling guarantees.

---
# Audience Q&A · Security, governance and support
### 32. How do we prevent secret or license leakage?
Use approved secret storage and scoped workload identities. Inject credentials and Flowable license material through approved runtime mechanisms; never commit them to Git, bake them into images, place them in prompts or expose them in logs. Verify that the enterprise license permits the deployment topology.

### 33. Who authorizes repository creation and Kubernetes deployment?
The developer reviews the plan, but server-side role and policy determine what can be created. Service identities receive narrowly scoped permissions for approved targets. Existing platform approvals still apply, including any infrastructure or deployment approval.

### 34. Can the developer customize the generated project?
Yes, within organizational standards. The team owns application code and business models. Changes to common dependencies, deployment controls or exception profiles should be reviewed. The platform must not inject team-specific business logic into the shared template.

### 35. Who owns the accelerator and supports failures?
Nominate an accountable platform owner for the catalog, generator, shared CI integration, compatibility testing, documentation and support. Application teams own their code and releases; infrastructure teams own shared services. Establish support boundaries and escalation paths during the pilot.

### 36. How do we update the template and dependencies?
Publish reviewed, versioned catalog/template releases and test compatibility. New applications use the approved profile; existing repositories remain pinned and receive reviewed upgrades. Avoid silently modifying deployed applications or forcing every team onto an untested version.

### 37. Can this be used across different crews or business groups?
Potentially, using role-scoped profiles for approved namespaces, ownership and deployment targets. Start with 2–3 independent teams and check whether the common foundation is genuinely reusable without embedding business-specific conditions in the platform.

### 38. What about audit, observability and compliance?
Record user identity, plan/catalog version, authorization, job and resource IDs, stage timestamps, pipeline results and deployment verification. Retain evidence per policy and sanitize logs. Use approved monitoring and alerting for the platform and generated applications.

### 39. How long will the pilot take and who will implement it?
We need a discovery and sizing exercise before committing dates or capacity. The main dependencies are enterprise artifact access, common starter compatibility, approved GitLab/registry/DEV permissions and security review. Agree owners and a small backlog, then estimate against actual infrastructure readiness.

### 40. Is this already working with real infrastructure?
No. The current HTML demonstrates the intended experience, architecture and proposed failure handling. The next milestone is a real golden application built and verified in an approved DEV environment, followed by actual provisioning and MCP integration. We should not represent the prototype as a production-ready solution.

---
# Quick reference · Hard questions and fallback demo
### Three statements to remember
**“AI is the interface; policy is the authority.”** The deterministic service and existing enterprise controls authorize and execute the work.

**“A running pod is not enough.”** READY requires real authenticated workflow completion and deployment evidence.

**“One name does not mean zero governance.”** Approved defaults are managed centrally; the developer reviews the plan and existing approval rules remain in force.

### What we need to validate before committing
- Exact approved Java / Spring Boot / Flowable Enterprise patch tuple, licensed artifacts, model packaging and classpath deployment behavior.
- Existing commons-workflow parent/BOM/starter coordinates, GitLab group, CI template, runner and Artifactory destinations and access.
- Kubernetes deployment standard, database/schema, secrets, ingress, network, resource limits, observability and DEV approvals.
- Approved AI host/MCP capabilities and tool authorization; existing portal or automation alternatives.
- Actual project volume, developer baseline, operating cost, ownership and security approval.

### Pilot measures to propose
| Measure | Proposed criterion |
|---|---|
| Hands-on setup | Target 5–15 minutes; report actual median and P90 |
| Total elapsed time | Measure end to end, including waits and failures |
| Setup effort reduction | Target >90%; compare equivalent baseline |
| Mandatory controls | All pilot repositories pass required controls |
| First-run success | Target at least 90% of eligible requests; report sample size |
| Reuse | 2–3 independent teams; no business-specific platform forks |
| Economics | Gross and net hours, plus incremental monetary costs |

### If you have only five minutes
Show 01 for 45 seconds, 02 and 03 for 90 seconds (skip optional failure if needed), 04 for 30 seconds, 05 for 60 seconds, 07 for 75 seconds. Mention that screen 06 holds approved defaults. Close with the pilot request.

### If the demo fails
Use the architecture screen directly via the sidebar. If a simulated run is stuck, navigate to 03 and click **Reset demo**, then start again; a reload returns all defaults. If clipboard access is blocked, use the selectable summary or skip copying. If the file cannot open, explain the seven-stage flow verbally using this guide. Do not switch to real infrastructure or claim the prototype is live.

### Final decision request
“Can we agree to sponsor a limited DEV pilot, nominate an accountable owner and two or three participating teams, and validate the architecture, security controls and actual setup savings before deciding on wider adoption?”

**Source alignment:** This guide follows the supplied companion HTML and implementation brief as available in the conversation. It does not verify internal repositories, vendor entitlements, deployed services, or actual delivery metrics. All suggested targets and timing are proposals for discussion.

# Search Results

**Query:** Azure DevOps sunset deprecation future industry analyst Microsoft platform consolidation insider perspectives
**Date:** 2025-10-27T14:14:00.504Z

## Answer

**Azure DevOps is not being sunset or imminently deprecated, but Microsoft is strategically consolidating its DevOps investments around GitHub, with Azure DevOps entering a phase of reduced innovation and gradual platform changes, especially in areas like OAuth and legacy integrations[2][9][10].**

**Essential context and supporting details:**

### 1. **Current Status: No Immediate Sunset or Deprecation**

- **Azure DevOps remains supported and operational.** Microsoft continues to release updates, security patches, and feature improvements, particularly around integration with GitHub and enhancements to Boards, Pipelines, and Test Plans[2][6][9].
- **Official communications and product roadmaps do not indicate a full deprecation or shutdown in the near term.** Existing enterprise users and legacy workloads are still supported, and migration timelines for any major changes (such as OAuth retirement) extend into 2026[2][4][9].

### 2. **Platform Consolidation: Microsoft’s Strategic Shift**

- **Microsoft is consolidating its DevOps strategy around GitHub.** Since acquiring GitHub in 2018, Microsoft has steadily shifted innovation, new feature development, and ecosystem investments toward GitHub, especially GitHub Actions for CI/CD and GitHub Copilot for AI-assisted development[10].
- **Azure DevOps is now considered a “finished product” by many industry analysts and insiders.** While it receives maintenance and compatibility updates, major new features are increasingly rare, and the focus is on interoperability with GitHub rather than standalone innovation[10].
- **Official guidance encourages hybrid use and migration planning.** Microsoft provides tooling and documentation for integrating Azure Boards and Pipelines with GitHub, and migration from Azure DevOps to GitHub is described as straightforward due to shared Git foundations[10].

### 3. **Key Deprecations and Lifecycle Changes**

- **OAuth Platform Retirement:** Starting April 2025, new Azure DevOps OAuth app registrations are no longer supported; existing apps will continue until full retirement in 2026. Developers are advised to migrate integrations to Microsoft Entra (Azure AD) and Personal Access Tokens (PATs)[2][4].
- **Other Service Retirements:** Microsoft is retiring legacy components such as unmanaged disks, older extensions, and certain features in related Azure services, with clear migration guides and timelines[1][3][8][10].
- **Mandatory SNI for HTTPS:** From April 2025, Server Name Indication (SNI) is required for all HTTPS connections to Azure DevOps, impacting outdated clients and integrations[2].

### 4. **Industry Analyst and Insider Perspectives**

- **Azure DevOps is still widely used, especially in enterprise and Microsoft-centric environments.** Its deep integration with Azure and legacy systems ensures continued relevance for many organizations[3][8][10].
- **GitHub dominates the developer ecosystem.** GitHub holds the largest market share for code hosting and collaboration (~77% in 2024), and Microsoft’s investments in GitHub Copilot, Actions, and Projects reinforce its position as the future of Microsoft’s DevOps strategy[10].
- **Migration is recommended but not urgent.** Analysts suggest planning for a transition to GitHub, especially for new projects, while maintaining Azure DevOps for existing workloads until feature parity and organizational readiness are achieved[10].

### 5. **Practical Implications for Teams**

- **Azure DevOps will remain available and supported for several years.** Organizations can continue to use it for current projects, but should monitor Microsoft’s lifecycle announcements and begin evaluating migration strategies for long-term resilience[2][9][10].
- **Hybrid and gradual migration is feasible.** Microsoft supports hybrid setups (e.g., GitHub repos with Azure Boards/Pipelines), and migration tooling is available to ease the transition[10].
- **Evaluate alternatives based on operational needs.** Teams should benchmark Azure DevOps against GitHub and other platforms (GitLab, Jenkins, Argo CD) considering compliance, cloud-native scale, and integration requirements[7][9].

---

**Summary Table: Azure DevOps vs. GitHub (2025)**

| Aspect                | Azure DevOps (2025)         | GitHub (2025)                  |
|-----------------------|-----------------------------|---------------------------------|
| Status                | Supported, reduced innovation | Primary focus, rapid innovation |
| Major Changes         | OAuth retirement, SNI required | New features (Copilot, Actions) |
| Migration Guidance    | Supported, gradual           | Official tooling, hybrid support|
| Market Share          | ~3% (enterprise focus)       | ~77% (developer ecosystem)      |
| Long-term Outlook     | Maintenance, eventual phase-out | Strategic consolidation         |

---

**Key Takeaways:**

- **Azure DevOps is not being immediately deprecated, but is entering a maintenance phase with reduced innovation and gradual retirement of legacy components[2][9][10].**
- **Microsoft’s DevOps future is centered on GitHub, and organizations should plan for eventual migration, leveraging hybrid setups and official tooling for a smooth transition[10].**
- **No urgent action is required for existing Azure DevOps users, but proactive planning and monitoring of Microsoft’s lifecycle announcements are strongly advised[2][9][10].**

## Citations

### 1. Product roadmap

**URL:** https://learn.microsoft.com/en-us/azure/devops/release-notes/features-timeline

# Azure DevOps Roadmap

- 2025-10-08

Feedback

| What's New | Developer Community | DevOps Blog | Documentation |

## Product roadmap

This feature list is a peek into our roadmap. It identifies some of the significant features we are currently working on and a rough timeframe for when you can expect to see them. It is not comprehensive but is intended to provide some visibility into key investments. At the top you will find a list of our large multi-quarter initiatives and the features that they break down into. Further down you will find the full list of significant features we have planned.

Each feature is linked to an article where you can learn more about a particular item. These features and dates are the current plans and are subject to change. The Timeframe columns reflect when we expect the feature to be available.... ### Improved Boards + GitHub Integration

The existing Azure Boards + GitHub integration has been in place for several years now. The integration is a great starting point, but it does not offer the level of traceability that our customers have grown accustomed to. Based on customer feedback, we have put together set of investments to enhance this integration. Our goal is to improve upon it so that Azure Boards customers who choose to use GitHub repositories can maintain an equivalent level of traceability to having repositories in Azure DevOps.

These investments include:

|Feature|Area|Quarter|
|--|--|--|
|Add link to GitHub commit or pull request from work item|Boards|2024 Q1|
|Show more details about a GitHub pull request|Boards|2024 Q1|
|Improve scalability when searching and linking GitHubrepos to an Azure DevOps project|Boards|2024 Q2|
|AB# links on GitHub pull request|Boards|2024 Q2|
|Create branch on GitHub repository from work item|Boards|2024 Q3|
|Auto link the merge commit|Boards|2025 Q1|
|Automatically link pull requests when linked to a GitHub branch|Boards|2025 Q1|
|Automatically remove branch links when their correspondingGitHub branches are deleted|Boards|2025 Q1|
|Show build status when using a YAML build pipeline withGitHub repository|Boards|2025 Q1|
|Support state transitions when merging a GitHub pull request|Boards|2025 Q2|
|! mentions support for GitHub pull requests|Boards|2025 Q2|
|Support for GitHub Enterprise Cloud with data residency|Boards|2025 Q3|
|MCP Server for Azure DevOps|General|2025 Q4|
|Support work item integration with the GitHub Copilot coding agent|Boards|2025 Q4|
|Scale improvements for connecting with GitHub repositories|Boards|2025 Q4|... ### Migrate to Managed DevOps Pools

Managed DevOps Pools is an evolution of Azure DevOps Virtual Machine Scale Set agent pools. It provides better pool scalability and reliability, simplifies pool management, and allows you to use the VM images from Microsoft-hosted agents on custom Azure VMs. You can read more about Managed DevOps Pools here. Features to support new scenarios will be added to Managed DevOps Pools and not Virtual Machine Scale Set pools. Managed DevOps Pools is generally available, so you can migrate your Virtual Machine Scale Set pools to Managed DevOps Pools and use them for production workflows, wherever possible.

You will find the detailed roadmap here.... ### Azure Test Plans improvements

Azure DevOps provides a variety of testing tools and integrations to support different testing needs. These include manual testing, automated testing, and exploratory testing. The platform allows for the creation and management of test plans and test suites, which can be used to track manual testing for sprints or milestones. Additionally, Azure DevOps integrates with CI/CD pipelines, enabling automated test execution and reporting.

We are ramping up our investments in this area in response to feedback from our most active customer base. Our focus will be on the following aspects of test management: improving end-to-end test traceability; extending support for various programming languages and frameworks for automated testing in Test Plans; redesigning workflows and experiences for consuming test runs and test results.

Below, you will find several investments that we plan to deliver as part of this initiative:

|Feature|Area|Quarter|
|--|--|--|
|Restore deleted test plans and test suites using REST API|Test Plans|2025 Q1|
|Auto-pause manual test case run|Test Plans|2025 Q1|
|Support for Java (JUnit) in Azure Test Plans|Test Plans|2025 Q2|
|Support for Python (PyTest) in Azure Test Plans|Test Plans|2025 Q2|
|Support for JavaScript (Jest) in Azure Test Plans|Test Plans|2025 Q2|
|Resume paused test cases on by default|Test Plans|2025 Q2|
|Advanced Test Case result history|Test Plans|2025 Q2|
|View Test Case State in Execute Tab|Test Plans|2025 Q2|
|New Test Plans directory|Test Plans|2025 Q2|
|Support YAML pipelines in Azure Test Plans|Test Plans|2025 Q4|
|Quick access to Test Results in Test Case|Test Plans|2025 Q4|
|Latest Test Outcome in Requirements|Test Plans|2025 Q4|
|New Test Run experience - Public Preview|Test Plans|2025 Q4|
|Enhanced Test Point Result Panel|Test Plans|2025 Q4|
|Support for JavaScript (Playwright) in Azure Test Plans|Test Plans|2025 Q4|

## All features

## Azure DevOps Services
|Timeframe|Feature|Area|
|--|--|--|
|**2025 Q4**|Commits search|General|
|**2025 Q4**|Manage high privilege scopes, pipeline decorators, and unpublished extensions|General|
|**2025 Q4**|MCP Server for Azure DevOps (GA)|General|
|**2025 Q4**|Support work item integration with the GitHub Copilot coding agent (GA)|Boards|
|**2025 Q4**|Scale improvements for connecting with GitHub repositories|Boards|
|**2025 Q4**|Improved filter experience for boards and backlogs|Boards|
|**2025 Q4**|Stage-level traceability|Pipelines|
|**2025 Q4**|Hosted macOS agents on Apple Silicon|Pipelines|
|**2025 Q4**|On-demand out of order execution of stages|Pipelines|
|**2025 Q4**|Support YAML pipelines in Azure Test Plans|Test Plans|
|**2025 Q4**|Latest Test Outcome in Requirements|Test Plans|
|**2025 Q4**|New Test Run experience - Public Preview|Test Plans|
|**2025 Q4**|Enhanced Test Point Result Panel|Test Plans|
|**2025 Q4**|Support for JavaScript (Playwright) in Azure Test Plans|Test Plans|
|**2025 Q4**|Advanced Security events streamed to Azure DevOps audit log|GitHub Advanced Security for Azure DevOps|
|**2025 Q4**|Link Boards items to Advanced Security Alerts|GitHub Advanced Security for Azure DevOps|
|**2025 Q4**|Adding additional metadata for dependency alerts to improve remediation|GitHub Advanced Security for Azure DevOps|
|**2025 Q4**|Security overview bulk enablement enhancements|GitHub Advanced Security for Azure DevOps|
|**2025 Q4**|Alert dismissal information displayed in alert detail view|GitHub Advanced Security for Azure DevOps|
|**2025 Q4**|Streamlining bulk enablement scenarios|GitHub Advanced Security for Azure DevOps|
|**2026 Q1**|Organization-level alerts view in security overview|GitHub Advanced Security for Azure DevOps|
|**Future**|Auditing GA|General|
|**Future**|Policies to disable authentication methods|General|
|**Future**|PR search|General|
|**Future**|Report YAML stage status in deployment control on work items|Boards|
|**Future**|Track repo cloning|Repos|
|**Future**|Ability to run tasks on next available Node version, if targetedversion is not available|Pipelines|
|**Future**|Support Pipelines App with GitHub Enterprise|Pipelines|
|**Future**|Service connections in checks|Pipelines|
|**Future**|Checks extensibility|Pipelines|
|**Future**|Seamless build pipeline integration for Test Case Run|Test Plans|
|**Future**|Support for Java (Playwright) in Azure Test Plan|Test Plans|
|**Future**|Support for Python (UnitTest & Robot) in Azure Test Plans|Test Plans|
|**Future**|Support for PHP (PHPUnit & Pest) in Azure Test Plans|Test Plans|
|**Future**|Customizable flaky test detection logic|Test Plans|
|**Future**|Package promote task in Azure Pipelines|Artifacts|
|**Future**|Deprecate old Azure Artifacts tasks in Azure Pipelines and default to new, auth-only tasks|Artifacts|
|**Future**|Dependabot Security Update Support|GitHub Advanced Security for Azure DevOps|
|**Future**|CodeQL default setup (one-click enablement)|GitHub Advanced Security for Azure DevOps|

### 2. 2025 Azure DevOps Alternatives: GitOps, CI/CD, and DevSecOps at ...

**URL:** https://windowsforum.com/threads/2025-azure-devops-alternatives-gitops-ci-cd-and-devsecops-at-scale.380793/

Microsoft’s Azure DevOps no longer sits unchallenged as the default CI/CD and ALM suite for every team — in 2025 a broad set of alternatives have matured into real, production-ready choices that often outpace Azure DevOps on ease of setup, GitOps alignment, cloud-native scale, or AI-assisted delivery. A recent industry roundup highlighted a cross-section of tools developers are trying this year, and this feature expands that snapshot into a practical guide: what each alternative actually delivers, which teams should consider it, and the migration and risk checklist you need before swapping core delivery infrastructure.

At the same time, the market has bifurcated along two axes: (1) all‑in‑one DevSecOps platforms that try to own the pipeline, security, and planning layers; and (2) best‑of‑breed, cloud‑native components (CI engines, GitOps controllers, artifact stores, policy gateways) that compose via standards and Git. Your team’s constraints — compliance, on‑prem vs cloud, binary asset size, and platform affinity (Azure, AWS, GCP) — should determine which axis you favor.

This article cross‑references vendor documentation, industry surveys, and independent project telemetry to verify key claims and give actionable recommendations. Where vendor claims or roadmaps are unresolved or rapidly changing, those are explicitly flagged — treat them as planning signals, not guarantees.

Flag: vendor marketing claims about “AI‑assisted security” should be treated cautiously — audit the models and retention policies and require human sign‑offs for high‑risk merges.

Choosing an Azure DevOps alternative in 2025 is not about “one tool to rule them all” but about matching platform properties to your operational model, compliance needs, and team velocity goals. Use the checklist and playbook above to convert exploratory interest into low‑risk, measurable pilots — then scale what passes the tests. The technology choices you make now will shape engineering productivity and operational resilience for years; invest the time to benchmark, pilot, and verify before making the switch.... ## Background / OverviewAzure DevOps has been a mainstream choice for end‑to‑end development lifecycles for years, but Microsoft’s product roadmap and ecosystem shifts are changing the calculus for some teams. Microsoft announced changes to the Azure DevOps OAuth platform in 2025 and signaled a longer lifecycle transition for older on‑premises components — moves that have accelerated evaluations of alternatives for teams worried about long‑term integration, identity, and support paths.

At the same time, the market has bifurcated along two axes: (1) all‑in‑one DevSecOps platforms that try to own the pipeline, security, and planning layers; and (2) best‑of‑breed, cloud‑native components (CI engines, GitOps controllers, artifact stores, policy gateways) that compose via standards and Git. Your team’s constraints — compliance, on‑prem vs cloud, binary asset size, and platform affinity (Azure, AWS, GCP) — should determine which axis you favor.

This article cross‑references vendor documentation, industry surveys, and independent project telemetry to verify key claims and give actionable recommendations. Where vendor claims or roadmaps are unresolved or rapidly changing, those are explicitly flagged — treat them as planning signals, not guarantees.... ## Argo CD and GitOps — the Kubernetes‑native delivery modelArgo CD has become the de‑facto GitOps controller for Kubernetes application delivery. CNCF and Argo‑maintainer surveys in 2025 showed strong adoption and satisfaction as Argo CD v3 improved performance and security — a clear signal that GitOps is now mainstream for Kubernetes deployments. If you build primarily on Kubernetes and want declarative, Git‑backed deployments, Argo CD is the natural alternative to pipeline‑centric CD tools.

- Strengths

- Declarative, continuous reconciliation from Git to cluster state.

- Scales to multi‑cluster, multi‑application environments with AppSets and ApplicationSets.

- High user satisfaction (NPS) and strong community support.

- Tradeoffs / Risks

- GitOps solves delivery; it does not, by itself, solve complex promotion business logic without orchestration layers (hence tools like Harness).

- Requires maturity in Kubernetes operations and Git workflow hygiene.

- Who should choose it

- Platform engineering teams standardizing on Kubernetes and wanting auditable, Git‑first deployment automation.... ## Migration and evaluation: a practical checklist (what to measure and trial)Every migration away from an established pipeline like Azure DevOps requires measuring current usage patterns and mocking realistic workloads in the candidate platform.

- Inventory and metrics (quantify what you actually use)

- Repo count, average repo size, and largest repositories (identify binary hotspots and LFS usage).

- CI run frequency, concurrency, average run time, peak concurrency, and required build resources.

- Integration list: artifact stores, secrets management, issue trackers, identity providers, and custom webhooks.

- Test migrations with representative projects

- Select 2–3 projects that represent the range of complexity (simple microservice, monorepo module, binary‑heavy consumer).

- Migrate source and pipeline as code, then run parallel CI/CD for a shadow period (read‑only for production artifacts) to validate behavior and timings.

- For Kubernetes workflows, verify Argo/Flux syncs and record any drift or environment promotion gaps.

- Verify security, compliance, and exportability

- Confirm SSO/SAML/OIDC integration and audit log capabilities.

- Test artifact and pipeline export/restore workflows (you will thank your future self during litigation, audit, or cloud migration).

- For regulated environments, validate where logs and artifacts are stored (data residency).

- Cost modeling

- Model monthly CI bill under expected concurrency (watch hosted minutes, credits, or consumption tiers).

- Include operational costs: runner maintenance, self‑hosted infrastructure, and engineers’ time.

- Plan the cutover

- Run a staggered migration with a shadow period.

- Train developers on new PR/pipeline idioms and provide migration templates and runbooks.

- Maintain an emergency rollback path to the previous system for at least one release cycle.... ## Migration playbook: step‑by‑step (practical)

- Run an inventory and baseline telemetry for 30 days.

- Choose a pilot project (representative complexity).

- Recreate pipelines as code in the target platform and run a parallel shadow CI for at least two sprint cycles.

- Validate security controls, RBAC, and auditability.

- Swap one non‑critical branch or environment to the new system and measure performance and developer feedback.

- Expand in waves, keeping an operational rollback plan and escalating any unresolved blockers.

## Critical analysis: strengths, blind spots, and long‑term risks

- Strengths across the field: a clear shift to GitOps for Kubernetes, rising adoption of cloud‑native CI, and stronger DevSecOps tooling baked into pipelines — all of which reduce integration friction and accelerate release velocity. Argo CD’s 2025 adoption figures and GitHub Actions usage metrics are proof points of this trend.

- Blind spots to watch

**Platform lock‑in**: heavy investment in provider‑specific actions, managed runners, or orchestrators can make future migration expensive. **Operational complexity**: adopting GitOps and Argo introduces new operational responsibilities (controller performance, cluster connectivity, and secrets handling). **Hidden costs**: credit‑based billing, enterprise support, and self‑hosted maintenance frequently outstrip initial expectations.

- Unverifiable or rapidly changing claims

- Vendor marketing around “AI rollback will eliminate manual intervention” is aspirational; teams should require reproducible test cases and measurable rollback success rates before depending on it for production safety.

- Roadmaps and end‑of‑life dates sometimes shift; verify Microsoft Azure DevOps lifecycle and OAuth retirement timelines against official notices during your planning window.... ## Final takeaways — how to decide this quarter

- Start with data: measure what you use today and map that to candidate platforms’ strengths. Migration regret most often comes from skipping a realistic, representative pilot.

- If your workflow is

*code‑centric and GitHub‑native*, GitHub Actions is the fastest win. If you need *integrated DevSecOps and compliance*, evaluate GitLab thoroughly. For *Kubernetes at scale*, standardize on Argo CD and consider an orchestration/control plane like Harness to tame fleet complexity. If you have an entrenched, highly customized legacy pipeline, **Jenkins**remains the defensible choice.

- Plan the migration like a release: visibility, rollback, and a shadow period matter as much as the technical cutover.

Choosing an Azure DevOps alternative in 2025 is not about “one tool to rule them all” but about matching platform properties to your operational model, compliance needs, and team velocity goals. Use the checklist and playbook above to convert exploratory interest into low‑risk, measurable pilots — then scale what passes the tests. The technology choices you make now will shape engineering productivity and operational resilience for years; invest the time to benchmark, pilot, and verify before making the switch.

**Source:**Analytics Insight Best Azure DevOps Alternatives to Try in 2025

### 3. The End of an Era: Azure DevOps Steps Aside for ... - Change Captain

**URL:** https://changecaptain.co/2025/07/22/why-do-we-use-it-4/

The writing’s on the wall. After years of maintaining two competing DevOps platforms, Microsoft is making its move—and it’s a big one. Azure DevOps, once a go-to solution for enterprise DevOps pipelines, is slowly being sunset in favor of GitHub, the code collaboration platform Microsoft acquired in 2018 for $7.5 billion.

Why does this matter? Because it marks a monumental shift in how Microsoft—and the world—builds, secures, and ships software.

This isn’t just a tooling change. It’s a strategic consolidation reshaping developer workflows, CI/CD practices, and the broader DevOps ecosystem. Microsoft has decided it’s time to stop competing with itself and focus on GitHub as its unified, future-proof DevOps platform.

Let’s break down why this shift is happening, what it means for your team, and how to plan your next move.

**What is Azure DevOps? What is GitHub?**

Both Azure DevOps and GitHub are platforms used by software teams to collaborate on code development. At the core of both platforms use the

**Git protocol**, the standard for modern version control—a distributed version control system that allows teams to track changes in code, manage branches, and collaborate safely. These platforms serve as **code repositories**—the essential foundation for all modern software engineering. **Azure DevOps**, launched by Microsoft in 2018 as the successor to Visual Studio Team Services (VSTS), includes a suite of tools for planning, building, testing, and delivering software (source). **GitHub**, also owned by Microsoft (acquired in 2018), is the world’s largest open-source code hosting platform, with deep integration into the developer ecosystem and the Microsoft cloud.... Both are excellent products—but it’s now clear Microsoft intends to consolidate its DevOps future around GitHub.

**Why Microsoft Is Transitioning from Azure DevOps to GitHub**

Ever since Microsoft acquired GitHub, industry analysts and developers alike questioned why Microsoft would continue supporting two nearly identical platforms. In effect, Microsoft was

**cannibalizing its own market share**—splitting engineering effort and confusing its customer base.

By shifting innovation toward GitHub and freezing major feature development on Azure DevOps, Microsoft unlocks several strategic advantages:

- Focuses resources on a single, rapidly growing platform

- Enables GitHub to grow faster and more intelligently

- Increases profitability by eliminating redundant product lines

As The Register puts it:

“Microsoft has long planned to steer customers toward GitHub as the centerpiece of its DevOps strategy.”

Microsoft has also published official guidance on using GitHub with Azure Pipelines and Boards to support hybrid teams during the transition.

**Does GitHub Have a Monopoly on Code Hosting?**

Some argue GitHub is nearing a monopoly. And looking at the numbers, they may have a point. But this dominance stems less from lock-in, and more from GitHub’s consistently strong developer experience.

GitHub offers unmatched ecosystem integration, a thriving open-source community, and AI-enhanced productivity through tools like... **GitHub Copilot** and **GitHub Actions**.

**Code Repository Market Share (2024 Estimates)**

|Platform|Market Share|Source|
|--|--|--|
|GitHub|~77%|Stack Overflow Developer Survey|
|GitLab|~12%|GitLab Market Overview|
|Bitbucket|~6%|Atlassian Insights|
|Azure DevOps|~3%|RedMonk Analysis|
|Other|~2%|Various sources|
GitHub’s open API ecosystem, robust integrations, and broad developer adoption have positioned it as the clear leader.

**Why Teams Choose GitHub Over Competitors** **Best-in-class developer experience**

- Massive open-source library and network effects

- GitHub Copilot for AI code generation and productivity

- Built-in security tools (e.g., secret scanning, code scanning)

- Native CI/CD with GitHub Actions

- Tight integration with Microsoft’s Azure ecosystem

**What’s Still Supported in Azure DevOps?**

Azure DevOps is still supported and maintained, but it is no longer a focus of major innovation. Microsoft continues to ship updates for compatibility, security, and GitHub integration.

As a Reddit user observed:

“Azure DevOps is not going anywhere anytime soon, but you should see it as a finished product. New major features are unlikely to be added.”... Microsoft’s own DevBlogs outline how GitHub is now the primary focus for new investments.

**Recommendations Moving Forward**

If your organization is still using Azure DevOps, now is the time to start planning a

**transition to GitHub**.

- Both platforms use the

**Git protocol**, so core repo migration is painless

- Microsoft provides official migration tooling

- GitHub now includes features that were once only available in Azure DevOps (e.g., GitHub Projects, GitHub Actions)

**Migration Timeline Estimate (for a mid-size org)**

|Task|Time Estimate|
|--|--|
|Repo migration & permissions|1–2 weeks|
|Rebuilding CI/CD with GitHub Actions|2–4 weeks|
|Testing & validation|1 week|
|Training & rollout|1–2 weeks|
**Total Estimate:** ~6–9 weeks for most companies

You can also use GitHub alongside Azure Boards and Pipelines in a hybrid setup.

**TL;DR: Azure DevOps is Stable, but GitHub is the Future**

- Azure DevOps is still supported—but no longer evolving

- GitHub is now the center of Microsoft’s DevOps strategy

- Migration is straightforward thanks to shared Git foundations

- Forward-thinking teams are already making the shift... **Change Captain: Fueling Innovation and Free Money for Software Teams**

While we don’t help with GitHub migrations,

**Change Captain is a GitHub Technology Partner** helping engineering and finance teams unlock massive hidden value from their software development investments.

Change Captain automates access to government tax incentives, helping organizations reclaim

**25–50% of their development spend annually**—with **no upfront cost**. We only charge **15% of the savings we deliver**, making it a true win-win.

But tax credits are just the beginning.

- Our platform simplifies

**tax amortization compliance**, helping teams meet IRC §174 requirements with defensible, location-based amortization data tied to real development activity.

- We streamline

**Cap Labor reporting**, moving qualifying engineering spend from the P&L to the balance sheet—raising EBITDA by an average of **15%**.

- We enforce

**software development compliance**, preventing code from being merged or deployed without proper testing, approvals, and enforced separation of responsibilities.

- And we give

**executives and FP&A teams real-time visibility**into what engineers are working on, where their time goes, and how much is being spent across all development projects.

There’s never been a better time to modernize your stack and your strategy.... Schedule a demo and start turning your code into cash.

**Related Reading:**

Microsoft Acquires GitHub for $7.5B

GitHub Copilot for Organizations

Why GitHub is Microsoft’s Long-Term DevOps Strategy

GitHub Actions vs Azure Pipelines

Reddit: Microsoft and GitHub Sales Discussion

Stack Overflow Developer Survey 2023

### 4. Product roadmap

**URL:** https://learn.microsoft.com/en-us/azure/devops/release-notes/features-timeline

# Azure DevOps Roadmap

- 2025-10-08

Feedback

| What's New | Developer Community | DevOps Blog | Documentation |

## Product roadmap

This feature list is a peek into our roadmap. It identifies some of the significant features we are currently working on and a rough timeframe for when you can expect to see them. It is not comprehensive but is intended to provide some visibility into key investments. At the top you will find a list of our large multi-quarter initiatives and the features that they break down into. Further down you will find the full list of significant features we have planned.

Each feature is linked to an article where you can learn more about a particular item. These features and dates are the current plans and are subject to change. The Timeframe columns reflect when we expect the feature to be available.... ### Improved Boards + GitHub Integration

The existing Azure Boards + GitHub integration has been in place for several years now. The integration is a great starting point, but it does not offer the level of traceability that our customers have grown accustomed to. Based on customer feedback, we have put together set of investments to enhance this integration. Our goal is to improve upon it so that Azure Boards customers who choose to use GitHub repositories can maintain an equivalent level of traceability to having repositories in Azure DevOps.

These investments include:

|Feature|Area|Quarter|
|--|--|--|
|Add link to GitHub commit or pull request from work item|Boards|2024 Q1|
|Show more details about a GitHub pull request|Boards|2024 Q1|
|Improve scalability when searching and linking GitHubrepos to an Azure DevOps project|Boards|2024 Q2|
|AB# links on GitHub pull request|Boards|2024 Q2|
|Create branch on GitHub repository from work item|Boards|2024 Q3|
|Auto link the merge commit|Boards|2025 Q1|
|Automatically link pull requests when linked to a GitHub branch|Boards|2025 Q1|
|Automatically remove branch links when their correspondingGitHub branches are deleted|Boards|2025 Q1|
|Show build status when using a YAML build pipeline withGitHub repository|Boards|2025 Q1|
|Support state transitions when merging a GitHub pull request|Boards|2025 Q2|
|! mentions support for GitHub pull requests|Boards|2025 Q2|
|Support for GitHub Enterprise Cloud with data residency|Boards|2025 Q3|
|MCP Server for Azure DevOps|General|2025 Q4|
|Support work item integration with the GitHub Copilot coding agent|Boards|2025 Q4|
|Scale improvements for connecting with GitHub repositories|Boards|2025 Q4|... ### Migrate to Managed DevOps Pools

Managed DevOps Pools is an evolution of Azure DevOps Virtual Machine Scale Set agent pools. It provides better pool scalability and reliability, simplifies pool management, and allows you to use the VM images from Microsoft-hosted agents on custom Azure VMs. You can read more about Managed DevOps Pools here. Features to support new scenarios will be added to Managed DevOps Pools and not Virtual Machine Scale Set pools. Managed DevOps Pools is generally available, so you can migrate your Virtual Machine Scale Set pools to Managed DevOps Pools and use them for production workflows, wherever possible.

You will find the detailed roadmap here.... ### Azure Test Plans improvements

Azure DevOps provides a variety of testing tools and integrations to support different testing needs. These include manual testing, automated testing, and exploratory testing. The platform allows for the creation and management of test plans and test suites, which can be used to track manual testing for sprints or milestones. Additionally, Azure DevOps integrates with CI/CD pipelines, enabling automated test execution and reporting.

We are ramping up our investments in this area in response to feedback from our most active customer base. Our focus will be on the following aspects of test management: improving end-to-end test traceability; extending support for various programming languages and frameworks for automated testing in Test Plans; redesigning workflows and experiences for consuming test runs and test results.

Below, you will find several investments that we plan to deliver as part of this initiative:

|Feature|Area|Quarter|
|--|--|--|
|Restore deleted test plans and test suites using REST API|Test Plans|2025 Q1|
|Auto-pause manual test case run|Test Plans|2025 Q1|
|Support for Java (JUnit) in Azure Test Plans|Test Plans|2025 Q2|
|Support for Python (PyTest) in Azure Test Plans|Test Plans|2025 Q2|
|Support for JavaScript (Jest) in Azure Test Plans|Test Plans|2025 Q2|
|Resume paused test cases on by default|Test Plans|2025 Q2|
|Advanced Test Case result history|Test Plans|2025 Q2|
|View Test Case State in Execute Tab|Test Plans|2025 Q2|
|New Test Plans directory|Test Plans|2025 Q2|
|Support YAML pipelines in Azure Test Plans|Test Plans|2025 Q4|
|Quick access to Test Results in Test Case|Test Plans|2025 Q4|
|Latest Test Outcome in Requirements|Test Plans|2025 Q4|
|New Test Run experience - Public Preview|Test Plans|2025 Q4|
|Enhanced Test Point Result Panel|Test Plans|2025 Q4|
|Support for JavaScript (Playwright) in Azure Test Plans|Test Plans|2025 Q4|

## All features

## Azure DevOps Services
|Timeframe|Feature|Area|
|--|--|--|
|**2025 Q4**|Commits search|General|
|**2025 Q4**|Manage high privilege scopes, pipeline decorators, and unpublished extensions|General|
|**2025 Q4**|MCP Server for Azure DevOps (GA)|General|
|**2025 Q4**|Support work item integration with the GitHub Copilot coding agent (GA)|Boards|
|**2025 Q4**|Scale improvements for connecting with GitHub repositories|Boards|
|**2025 Q4**|Improved filter experience for boards and backlogs|Boards|
|**2025 Q4**|Stage-level traceability|Pipelines|
|**2025 Q4**|Hosted macOS agents on Apple Silicon|Pipelines|
|**2025 Q4**|On-demand out of order execution of stages|Pipelines|
|**2025 Q4**|Support YAML pipelines in Azure Test Plans|Test Plans|
|**2025 Q4**|Latest Test Outcome in Requirements|Test Plans|
|**2025 Q4**|New Test Run experience - Public Preview|Test Plans|
|**2025 Q4**|Enhanced Test Point Result Panel|Test Plans|
|**2025 Q4**|Support for JavaScript (Playwright) in Azure Test Plans|Test Plans|
|**2025 Q4**|Advanced Security events streamed to Azure DevOps audit log|GitHub Advanced Security for Azure DevOps|
|**2025 Q4**|Link Boards items to Advanced Security Alerts|GitHub Advanced Security for Azure DevOps|
|**2025 Q4**|Adding additional metadata for dependency alerts to improve remediation|GitHub Advanced Security for Azure DevOps|
|**2025 Q4**|Security overview bulk enablement enhancements|GitHub Advanced Security for Azure DevOps|
|**2025 Q4**|Alert dismissal information displayed in alert detail view|GitHub Advanced Security for Azure DevOps|
|**2025 Q4**|Streamlining bulk enablement scenarios|GitHub Advanced Security for Azure DevOps|
|**2026 Q1**|Organization-level alerts view in security overview|GitHub Advanced Security for Azure DevOps|
|**Future**|Auditing GA|General|
|**Future**|Policies to disable authentication methods|General|
|**Future**|PR search|General|
|**Future**|Report YAML stage status in deployment control on work items|Boards|
|**Future**|Track repo cloning|Repos|
|**Future**|Ability to run tasks on next available Node version, if targetedversion is not available|Pipelines|
|**Future**|Support Pipelines App with GitHub Enterprise|Pipelines|
|**Future**|Service connections in checks|Pipelines|
|**Future**|Checks extensibility|Pipelines|
|**Future**|Seamless build pipeline integration for Test Case Run|Test Plans|
|**Future**|Support for Java (Playwright) in Azure Test Plan|Test Plans|
|**Future**|Support for Python (UnitTest & Robot) in Azure Test Plans|Test Plans|
|**Future**|Support for PHP (PHPUnit & Pest) in Azure Test Plans|Test Plans|
|**Future**|Customizable flaky test detection logic|Test Plans|
|**Future**|Package promote task in Azure Pipelines|Artifacts|
|**Future**|Deprecate old Azure Artifacts tasks in Azure Pipelines and default to new, auth-only tasks|Artifacts|
|**Future**|Dependabot Security Update Support|GitHub Advanced Security for Azure DevOps|
|**Future**|CodeQL default setup (one-click enablement)|GitHub Advanced Security for Azure DevOps|

### 5. Is Azure DevOps "Dead"?

**URL:** https://www.bensampica.com/post/isazdodead/

# Is Azure DevOps "Dead"?

## Table of Contents

## Introduction

You will have to excuse the hyperbolic title but I think there’s no fewer words I can use to accurately sum up the features of Azure DevOps (AzDo) compared to GitHub. Also, let me start this off by saying I, in no way, am paid by Microsoft to shill GitHub. In fact, both of these products are Microsoft products. But one (hint: it’s Azure DevOps) has been silently gasping for air for years. In the following article, I do not claim that GitHub reigns supreme among developer productivity or is the best toolchain. But there is no doubt in my mind that Azure DevOps has been put on life support.

Am I biased towards GitHub? I would argue no. I promise all I am biased in favor of is boring technology, turn-key solutions for myself and my team, and constantly evolving tools to handle ever-increasing complex, demanding problems. My mind is simple and the enemy of all developers is complexity; I want to do more with less because I like to

**build stuff people love**.

I use Azure DevOps at my current place of work and as we look to the horizon to weigh all the options, I decided to take it upon myself to write this guide that will outline features that are missing in AzDo that I find

*incredibly useful* in software delivery work. I’m going to favor things that are important to *me* and my current organization. This means features that are public-focused like GitHub Gists, which Azure DevOps doesn’t have but are awesome, or GitHub Boards (we use JIRA) aren’t going to be covered. The level of introspection and depth will vary but I can guarantee two things:

- I will assume you’re at least somewhat familiar with developer tooling and software delivery as to not have to waste words on preambles of setup.

- I will include examples in the form of pictures, code snippets, links to code, etc..

Okay, that’s enough putting up defensive walls and pre-explaining my position of what the hell this post is.

Let’s start from the beginning.... ### Creating & Managing Pipelines / Workflows

There are some features in Azure DevOps that remain unimplemented or half-baked when it comes to

`Pipelines`. For example, Azure DevOps has the concept of

*secure files* in order to be able to download and read files (like certificates) during pipeline runs. There is a feature underneath secure files called *Properties* which is completely undocumented and appears to be unusable. It would be great to store certificate passwords alongside their secrets, but at the moment this is impossible (and has been for at least four years).

Additionally, pipelines themselves must be associated manually with yaml files located in repositories which is just another place where they need their own permission structure (like secrets, build validation, and documentation).

In GitHub, workflows YAML files are discovered automatically when committed to the repository.

I’m not going to dive into all the ways that GitHub Actions allow much more expressive YAML pipelines which simplify some jankiness and verbosity of Azure DevOps but you can look at the examples here or even plug in your own YAML files and watch them shrink. However, one feature I do want to call out that is present in Github Actions (and not Azure DevOps) is the multitude of triggers that are supported. For example, you can trigger workflows based on pull request reviews being submitted, declined, labels added, and so much more. For example:

```

on:

pull_request: # Will trigger on any of the below labels being added to the PR

types:

- labeled

- ready_for_review

- review_request_removed

- review_requested

- synchronize

- unlabeled

pull_request_review: # Will trigger on a PR review being submitted or dismissed.

types:

- dismissed

- submitted

```

These types of triggers play right into bots, of which there is a lot of capabilities available to automate a lot of mundane repository or code tasks.... ### Secret / Variable Management

Like the Documentation section, pipeline secrets and variables in Azure DevOps are managed outside the repository in the

`Library` section, with their own permission structure. Secrets are “

*optionally*” secret and must be manually locked in order to actually hide them and must be replaced. If they aren’t locked, they’re a variable and viewable.

However, in GitHub, secrets and variables are two separate things and referenced in two separate ways in workflows. Secrets, once set, are always secret and only can be replaced. Advanced GitHub features pair really well here to make sure secrets always stay secret and that people aren’t accidentally setting secrets as variables (see the Bots section).

GitHub also has the capability of adding

*organization secrets & variables*, notably missing from Azure DevOps. These secrets & variables can be brought into any pipeline across the entire organization, but managed by a core team (like an Identity Access team).

### Artifact Registry

Azure DevOps and GitHub both provide common package hosting for shared libraries like

*NuGet* and *npm* packages. However, GitHub also provides container hosting as part of their offering which is called GitHub Packages that helps reduce the amount of novel tooling needed to host and share containers throughout an organization.... ### The Service’s API

Have you tried to use Azure DevOps’s API to do things? At best, you’ll find documentation that is only

*slightly* out of date with their actual API. At worst, you’ll find some random thread off of Google where an answer recommends using a “hidden” API with only a HTTP verb and a URL as your north star. I’m particularly salty about this one as I tried to programmatically migrate repositories from one Azure DevOps project to another over a year ago and found it hilariously frustrating to pull off (if I didn’t laugh about it, I’d cry). GitHub’s API has some faults, but the documentation has been solid every time I have used it.

Security wise, GitHub allows much more fine-grained control over personal access tokens that are used to authorize with the GitHub API compared to Azure DevOps, enabling a least-permissive approach. Additionally, check out the Bots section to see the automatic protections in place for secret leakage.

### Adoption

I’m not going to pull out all the different adoption metrics GitHub has as it’s absurd (100million public repositories, for example) so I’ll stick with a personal anecdote. I just finished attending .NET Conference 2023, run by Microsoft itself, a few weeks ago. These folks are the prime candidates for using Azure DevOps - Microsoft employees, .NET Developers, overwhelmingly use Visual Studio, and Azure. All throughout the conference, every speaker that gave a presentation besides a

*single one* was using GitHub to share, host, and deploy their code.

As an aside, of those that were visible, there were more MacBooks than Surface’s too 🤔.... ### Templating Repositories

Azure DevOps has no templating capabilities besides old-fashioned cloning.

GitHub allows you to create template repositories that can be used as a starting point for new projects. These templates can include files, directories, and even default issues or pull requests. This helps maintain consistency across projects and saves time on initial project setup; it is something I have used at every step of my career. As a bit of trivia - this website itself was generated from a GitHub template.

### Auditing

Azure DevOps’ Auditing has a narrower set of events it tracks for users but is probably adequate for most organizations. However, they only store audit logs for 90 days and only let you filter by a date range.

In contrast, GitHub Audit Logs have a wider set of events that are tracked but the power really comes in how you can query them. All event categories can be filtered on, including searching by user, correlation id, repository, and much more. Additionally, you can use arithmetic operators like

`>` and

`<` to search ranges (like dates),

`=` to search for specific keywords, or

`-` to exclude things. As an added bonus, GitHub also stores audit logs for 6 months which could narrow down the window that you need to ship them somewhere else (but no worries the API is good).... ## Summary

So is Azure DevOps “dead”? No, of course not. But I hope you at least understand where I’m coming from. A vast amount of features are missing from Azure DevOps and, looking at their lean list of things shipped in the last few years, likely never coming. Since using the above features in my daily work, I consider them to be vital tools to do more with less and reduce toil whilst operationally increasing security.

Underneath a lot of these missing features is fundamentally a difference of approaches, which can really be summed up as this: Azure DevOps views its “Projects” as the center of the universe, with the management of

`Wikis`, the variables/secrets in its

`Library`, as well as builder & releaser of

`Pipelines` and

`Repos` as all each being different people and little overlap. GitHub views the repository itself as the center of the universe and is structured as such - most of the information that is a dozen or so clicks away is readily available on a

*single page* at the root GitHub repository, with most other information one click away.

That is not to say that GitHub Organizations and projects don’t wrap repositories up into configurable units with global policies, but that GitHub has strongly modeled itself with the premise that the creation, management, and deployment of code at the repository level has shifted-left to a single team in the majority of cases instead of Azure DevOps’ “programming team”, “release team”, and “support team” user interface layout.

## Metadata

```json
{
  "planId": "plan_32",
  "executionTime": 40234,
  "replanned": false
}
```

## Reasoning Insights

- Query complexity: medium (1.20)
- Temporal focus: predictive analysis
- Using advanced heuristic analysis

**Confidence:** 85.0%

## Planning Log

```
🎯 GOAP Planning & Execution Log
================================
🧠 Strange Loop Reasoning:
  • Query complexity: medium (1.20)
  • Temporal focus: predictive analysis
  • Using advanced heuristic analysis
  • Confidence: 85.0%

📋 Plan Execution Summary:
  • Steps executed: 4
  • Success: Yes
  • Replanned: No
```

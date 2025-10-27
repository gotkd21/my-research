# Search Results

**Query:** Microsoft Azure DevOps roadmap 2025 future plans investment strategy updates deprecation
**Date:** 2025-10-27T14:19:37.368Z

## Answer

Microsoft’s Azure DevOps roadmap for 2025 emphasizes **AI-driven automation, deeper GitHub integration, enhanced security, improved pipeline management, and continued investment in cloud-native and hybrid capabilities**. Microsoft is not deprecating Azure DevOps in 2025, but is evolving the platform with new features and strategic investments, while encouraging tighter integration with GitHub and modern security practices.

---

### Key Investment Areas and Feature Updates for 2025

**1. AI-Driven Pipelines and Automation**
- Azure DevOps is introducing **AI-based recommendations** for pipeline optimization, helping developers streamline CI/CD processes and reduce manual configuration[1][10].
- AI is also being used for **anomaly detection, predictive failure analysis, and resource optimization**, making pipelines smarter and more resilient[9][10].

**2. Enhanced GitHub Integration**
- Microsoft is investing heavily in **seamless Azure Boards + GitHub integration** to provide traceability and workflow parity for teams using GitHub repositories[1][3].
- Upcoming features (2025 Q1–Q4) include:
  - **Auto-linking merge commits and pull requests**
  - **Build status visibility for YAML pipelines using GitHub repos**
  - **Support for GitHub Enterprise Cloud with data residency**
  - **Integration with GitHub Copilot for work items**
  - **Scalability improvements for connecting to GitHub repositories**[1][3].

**3. Managed DevOps Pools and Pipeline Infrastructure**
- **Managed DevOps Pools** are replacing older VM Scale Set agent pools, offering better scalability, reliability, and simplified management[1][2][4].
- New features in late 2025:
  - **Default NAT gateway** for outbound internet access (with associated Azure costs)
  - **Service Tag and static outbound IPs** for easier firewall whitelisting
  - **Log Analytics integration** for centralized pipeline log analysis
  - **Project-level pool creation and agent recycling** for more granular control[2][4].
- **Pipeline flexibility**: Teams can now **resume specific pipeline stages out of order**, and “stage-level traceability” is improved for better auditability[2][3].

**4. Security and DevSecOps**
- **Unified security tools**: Built-in vulnerability scanning and compliance checks are now integrated into CI/CD pipelines[1][9][10].
- **Transition to Microsoft Entra (formerly Azure AD) for OAuth authentication**: New OAuth app registrations must use Entra from March 2025, with legacy OAuth apps supported until 2026[9].
- **Minimizing credential theft**: Microsoft is reducing reliance on personal access tokens (PATs) and deepening Entra integration for stronger authentication[6][9].
- **DevSecOps practices**: Security is now embedded throughout the development lifecycle, with automated scans and policy enforcement[9][10].

**5. Test Management and Quality**
- **Azure Test Plans** is receiving significant updates:
  - **Support for more languages** (JUnit, PyTest, Jest, Playwright)
  - **YAML pipeline integration**
  - **Advanced test result history and traceability**
  - **Redesigned test run experiences**[1][3].

**6. Cloud and Multi-Cloud Flexibility**
- Azure DevOps is making it easier to deploy across **Azure, AWS, and GCP**, supporting hybrid and multi-cloud workflows[1][10].
- New hosted agent images (Ubuntu 24.04, Windows Server 2025, macOS 15/Apple Silicon) are available for broader compatibility[2][4].

---

### Strategic Direction and Long-Term Outlook

- **No Immediate Deprecation**: Azure DevOps is not being deprecated in 2025. Microsoft continues to invest in both the cloud service and the on-premises Azure DevOps Server, though GitHub is evolving faster and may eventually supplant some Azure DevOps workloads in the long term[4][7].
- **Hybrid and Enterprise Focus**: Azure DevOps remains a key platform for enterprises needing **end-to-end traceability, compliance, and hybrid/on-premises support**—areas where GitHub alone may not suffice[5][7].
- **AI and Low-Code/No-Code Integration**: Microsoft is integrating low-code/no-code platforms and AI-driven features to democratize DevOps and accelerate automation for non-developers[9][10].

---

### Deprecation and Migration Guidance

- **Classic Release Pipelines**: Microsoft is pushing users toward **YAML pipelines**, with feature parity and migration tools, but classic pipelines are not yet deprecated[2][3].
- **OAuth App Registration**: New OAuth apps must use Microsoft Entra from March 2025; existing apps will be supported until 2026[9].
- **Artifacts Tasks**: There are plans to **deprecate old Azure Artifacts tasks** in favor of new, authentication-only tasks in the future[1][3].

---

### Summary Table: Major Azure DevOps Roadmap Themes for 2025

| Theme                        | Key Updates/Features (2025)                                                                                  |
|------------------------------|-------------------------------------------------------------------------------------------------------------|
| **AI & Automation**          | AI-driven pipeline optimization, anomaly detection, Copilot integration                                     |
| **GitHub Integration**       | Enhanced Boards + GitHub traceability, Copilot agent, Enterprise Cloud support                              |
| **Pipeline Infrastructure**  | Managed DevOps Pools, NAT gateway, Log Analytics, static IPs, project-level pools, agent recycling         |
| **Security**                 | Entra authentication, DevSecOps, built-in vulnerability scanning, reduced PAT reliance                      |
| **Test Management**          | Multi-language support, YAML integration, advanced test history, new test run UI                            |
| **Cloud Flexibility**        | Multi-cloud deployment support, new hosted agent images                                                     |
| **Deprecation**              | Classic pipeline migration to YAML, OAuth app registration changes, future deprecation of old Artifacts tasks|

---

### References

- [Microsoft Azure DevOps official roadmap and feature timeline][1][3][4][6]
- [Recent update summaries and analysis][2][7][10]
- [Security and authentication transition details][9]
- [Test Plans and pipeline improvements][1][3][4]
- [No official deprecation of Azure DevOps in 2025, but long-term shift toward GitHub for some workloads][4][7]

---

**In summary:** Azure DevOps in 2025 is focused on AI-powered automation, deeper GitHub integration, improved security, and modern pipeline management, with no immediate plans for deprecation. Microsoft is investing in both cloud and on-premises DevOps solutions, while encouraging best practices in security, automation, and hybrid cloud deployments[1][2][3][4][9][10].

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

### 2. Azure DevOps Roadmap 2025: What Developers Need to Know

**URL:** https://visualpathblogs.com/azure-devops-with-devsecops/azure-devops-roadmap-2025/

# Azure DevOps Roadmap 2025: What Developers Need to Know

**Introduction**

The world of software development is changing faster than ever.

**Azure DevOps Roadmap **2025 brings new tools, updates, and workflows designed to help developers, testers, and cloud engineers streamline their projects. Microsoft is pushing forward with modern practices, improved automation, and deeper integration with cloud and AI.

To understand why developers should focus on Azure DevOps in 2025, let us walk step by step through the new roadmap, its features, and its impact.

**1. Key Concepts in Azure DevOps 2025**

Azure DevOps is not just a single tool. It is a complete platform that brings collaboration, automation, and continuous delivery together.

The 2025 roadmap highlights:

- Seamless

**GitHub**integration.

- Smarter pipelines with AI-based recommendations.

- Better security and compliance for enterprises.

- Support for hybrid and multi-cloud deployments.

These concepts make it essential for every developer to keep up with the platform.

**2. Major Updates and New Features**

Microsoft has rolled out new updates in 2025:

**AI-Driven Pipelines**: Developers get suggestions for pipeline optimization. **Unified Security Tools**: Built-in checks for vulnerabilities. **Cloud Flexibility**: Easier deployments across Azure, AWS, and GCP. **Improved Boards**: Enhanced dashboards for agile teams.... For those starting their learning journey, enrolling in an

**Azure DevOps Course** can help developers explore these new features in detail.

**3. Key Differences from Previous Versions**

The roadmap also shows how Azure DevOps 2025 differs from older releases:

- More automation with AI.

- Deeper connection with GitHub Actions.

- Better scalability for enterprise-level apps.

- Enhanced user experience with a simplified interface.

These changes make

**Azure DevOps Training Online** even more valuable for both new learners and working professionals who want to stay updated.

**4. Practical Examples of Azure DevOps in Action**

Let us consider a few real-world use cases:

**A startup**can use Azure DevOps pipelines to deploy its app to the cloud with speed. **An enterprise**can manage hundreds of developers across regions using Boards and Repos. **A cloud engineer**can build workflows that span Azure and AWS using service connections.

These examples show why mastering the toolset through

**Microsoft Azure DevOps Training** can add strong value to career growth.

**5. Benefits for Developers and Teams**

Here are the major benefits developers gain from following the

**Azure DevOps Roadmap 2025**:

- Faster software delivery with CI/CD pipelines.

- Stronger collaboration between developers and testers.

- Cloud-ready tools that scale with business needs.

- Increased job opportunities as Azure DevOps continues to grow.... Teams that adopt the new roadmap early will gain a strong competitive advantage.

**6. FAQs**

**Q. What is the Azure DevOps Roadmap 2025?**

**Q. Why should developers learn Azure DevOps in 2025?**

The latest updates focus on automation, cloud flexibility, and enterprise scalability. Learning through an Azure DevOps Course or structured training can help developers stay relevant in the market.

**Q. Does Azure DevOps work with GitHub?**

Yes. Azure DevOps now has seamless integration with GitHub. Developers can manage code, workflows, and pipelines without switching platforms.

**Q. Is Azure DevOps suitable for beginners?**

Absolutely. It is designed for both beginners and experienced developers. With the right guidance, such as from Visualpath hands-on sessions, anyone can start building and deploying with confidence.

**Q. How can I start learning Azure DevOps?**

Beginners can join Visualpath’s Azure DevOps Training Online or Microsoft Azure DevOps Training. These programs provide hands-on projects and updated content aligned with the 2025 roadmap.

**Conclusion**

The Azure DevOps

**Roadmap 2025** shows that Microsoft is committed to making DevOps smarter, faster, and more collaborative. Developers who stay updated with these changes will be better prepared for the future of software delivery. By learning step by step, using modern tools, and exploring structured programs, professionals can stay ahead in the competitive IT world.... For more insights, read our previous blog:

** Why Azure DevOps Is Important for Developers in 2025**

### 3. 🚀 Azure DevOps: The 2025 Renaissance

**URL:** https://www.codeframer.tech/blogs/azure-devops-the-2025-renaissance

# 🚀 Azure DevOps: The 2025 RenaissancePosted by: Team Codeframer | @codeframer

### 1. Transition to Microsoft Entra for OAuth Authentication

In a pivotal move, Microsoft announced that starting March 3, 2025, new registrations of Azure DevOps OAuth apps will no longer be accepted. This marks the beginning of a transition towards the Microsoft Identity platform, with developers encouraged to register new Entra applications instead.Existing Azure DevOps OAuth apps will continue to function until their official end-of-life, slated for 2026.This shift aims to enhance security and streamline authentication processes across Microsoft's ecosystem.

### 2. Embracing AI-Driven Automation

Artificial Intelligence (AI) is becoming an integral component of DevOps workflows. In 2025, Azure DevOps is integrating AI to automate repetitive tasks, enhance anomaly detection, and optimize resource management. Machine learning algorithms are being leveraged to predict system failures and address them proactively, significantly improving uptime and reliability.

### 3. Infrastructure as Code (IaC) Becomes Mainstream

Infrastructure as Code (IaC) is gaining widespread adoption, allowing teams to manage and provision infrastructure using code. This approach ensures consistency across environments and accelerates deployment cycles. Tools like Terraform, Ansible, and CloudFormation are leading the way, offering powerful solutions for managing complex infrastructure.

### 4. Integration of Low-Code/No-Code Platforms

The rise of low-code and no-code platforms is democratizing application development. Azure DevOps is adapting by integrating these platforms into its workflows, enabling non-developers to contribute to automation efforts. This integration facilitates faster application development and reduces dependency on specialized developers.

### 5. Focus on Security with DevSecOps

Security is taking center stage in DevOps practices. The integration of security into every stage of the development lifecycle, known as DevSecOps, is becoming standard. Azure DevOps is incorporating security scans directly into CI/CD pipelines, ensuring that every code commit is automatically checked for vulnerabilities and compliance issues.... ## 📈 Why Azure DevOps is Trending Now

The convergence of these developments positions Azure DevOps as a central hub for modern software development practice. Its adaptability to emerging trends like AI integration, infrastructure automation, and enhanced security measures makes it a compelling choice for organizations aiming to streamline their development workflow.

## 🔮 Looking Ahead

As we progress through 2025, Azure DevOps is poised to further evolve, embracing innovations that cater to the dynamic needs of development teas Staying informed about these changes will be crucial for organizations seeking to maintain a competitive edge in the rapidly advancing tech landscae.

### 4. Azure DevOps Roadmap 2025: What Developers Need to Know

**URL:** https://visualpathblogs.com/azure-devops-with-devsecops/azure-devops-roadmap-2025/

# Azure DevOps Roadmap 2025: What Developers Need to Know

**Introduction**

The world of software development is changing faster than ever.

**Azure DevOps Roadmap **2025 brings new tools, updates, and workflows designed to help developers, testers, and cloud engineers streamline their projects. Microsoft is pushing forward with modern practices, improved automation, and deeper integration with cloud and AI.

To understand why developers should focus on Azure DevOps in 2025, let us walk step by step through the new roadmap, its features, and its impact.

**1. Key Concepts in Azure DevOps 2025**

Azure DevOps is not just a single tool. It is a complete platform that brings collaboration, automation, and continuous delivery together.

The 2025 roadmap highlights:

- Seamless

**GitHub**integration.

- Smarter pipelines with AI-based recommendations.

- Better security and compliance for enterprises.

- Support for hybrid and multi-cloud deployments.

These concepts make it essential for every developer to keep up with the platform.

**2. Major Updates and New Features**

Microsoft has rolled out new updates in 2025:

**AI-Driven Pipelines**: Developers get suggestions for pipeline optimization. **Unified Security Tools**: Built-in checks for vulnerabilities. **Cloud Flexibility**: Easier deployments across Azure, AWS, and GCP. **Improved Boards**: Enhanced dashboards for agile teams.... For those starting their learning journey, enrolling in an

**Azure DevOps Course** can help developers explore these new features in detail.

**3. Key Differences from Previous Versions**

The roadmap also shows how Azure DevOps 2025 differs from older releases:

- More automation with AI.

- Deeper connection with GitHub Actions.

- Better scalability for enterprise-level apps.

- Enhanced user experience with a simplified interface.

These changes make

**Azure DevOps Training Online** even more valuable for both new learners and working professionals who want to stay updated.

**4. Practical Examples of Azure DevOps in Action**

Let us consider a few real-world use cases:

**A startup**can use Azure DevOps pipelines to deploy its app to the cloud with speed. **An enterprise**can manage hundreds of developers across regions using Boards and Repos. **A cloud engineer**can build workflows that span Azure and AWS using service connections.

These examples show why mastering the toolset through

**Microsoft Azure DevOps Training** can add strong value to career growth.

**5. Benefits for Developers and Teams**

Here are the major benefits developers gain from following the

**Azure DevOps Roadmap 2025**:

- Faster software delivery with CI/CD pipelines.

- Stronger collaboration between developers and testers.

- Cloud-ready tools that scale with business needs.

- Increased job opportunities as Azure DevOps continues to grow.... Teams that adopt the new roadmap early will gain a strong competitive advantage.

**6. FAQs**

**Q. What is the Azure DevOps Roadmap 2025?**

**Q. Why should developers learn Azure DevOps in 2025?**

The latest updates focus on automation, cloud flexibility, and enterprise scalability. Learning through an Azure DevOps Course or structured training can help developers stay relevant in the market.

**Q. Does Azure DevOps work with GitHub?**

Yes. Azure DevOps now has seamless integration with GitHub. Developers can manage code, workflows, and pipelines without switching platforms.

**Q. Is Azure DevOps suitable for beginners?**

Absolutely. It is designed for both beginners and experienced developers. With the right guidance, such as from Visualpath hands-on sessions, anyone can start building and deploying with confidence.

**Q. How can I start learning Azure DevOps?**

Beginners can join Visualpath’s Azure DevOps Training Online or Microsoft Azure DevOps Training. These programs provide hands-on projects and updated content aligned with the 2025 roadmap.

**Conclusion**

The Azure DevOps

**Roadmap 2025** shows that Microsoft is committed to making DevOps smarter, faster, and more collaborative. Developers who stay updated with these changes will be better prepared for the future of software delivery. By learning step by step, using modern tools, and exploring structured programs, professionals can stay ahead in the competitive IT world.... For more insights, read our previous blog:

** Why Azure DevOps Is Important for Developers in 2025**

### 5. Product roadmap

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

## Metadata

```json
{
  "planId": "plan_41",
  "executionTime": 116933,
  "replanned": false
}
```

## Reasoning Insights

- Query complexity: medium (1.10)
- Detected domains: recent
- Temporal focus: specific timeframe
- Using advanced heuristic analysis

**Confidence:** 95.0%

## Planning Log

```
🎯 GOAP Planning & Execution Log
================================
🧠 Strange Loop Reasoning:
  • Query complexity: medium (1.10)
  • Detected domains: recent
  • Temporal focus: specific timeframe
  • Using advanced heuristic analysis
  • Confidence: 95.0%

📋 Plan Execution Summary:
  • Steps executed: 4
  • Success: Yes
  • Replanned: No
```

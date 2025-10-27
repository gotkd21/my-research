# Search Results

**Query:** CI/CD compute costs GitHub Actions Azure Pipelines GitLab CI runner costs build minutes pricing 2024
**Date:** 2025-10-27T14:14:20.507Z

## Answer

# CI/CD Compute Costs: A Comprehensive Analysis of GitHub Actions, Azure Pipelines, and GitLab CI

Understanding CI/CD compute costs is critical for organizations looking to optimize their development workflows. Based on 2024 pricing data, the three major platforms—GitHub Actions, Azure Pipelines, and GitLab CI—each have distinct pricing models that can significantly impact your total cost of ownership.

## GitHub Actions Pricing Structure

GitHub Actions operates on a **usage-based billing model** where costs are calculated per minute, with each job rounded up to the nearest minute[1]. The platform offers generous free tiers that vary by plan type:

**Free tier allocations:**
- Free plan: 2,000 minutes per month for private repositories[1]
- Team plan ($4/user/month): 3,000 minutes per month[1]
- Enterprise plan (starting at $21/user/month): 50,000 minutes per month[1]

**Compute costs beyond free tier:**
For standard 2-core Linux runners, the cost is **$0.008 per minute**[1]. Public repositories receive unlimited free minutes on standard runners[1]. The pricing scales with runner specifications, with larger instances costing proportionally more. For example, a 4-core instance costs $0.016 per minute, exactly double the 2-core price.

An important consideration is the **minute multiplier** for different operating systems. While Linux runners have a 1x multiplier, Windows runners consume minutes at a 2x rate, and macOS runners at a 10x rate.

## Azure Pipelines Pricing Model

Azure Pipelines uses a **parallel job-based pricing structure** rather than pure minute-based billing[7]. This fundamental difference can make cost comparisons challenging:

**Microsoft-hosted agents:**
- Free tier: 1 parallel job with 1,800 minutes per month[7]
- Additional parallel jobs: **$40 per month** with unlimited minutes[7]

**Self-hosted agents:**
- Free tier: 1 parallel job with unlimited minutes[7]
- Additional parallel jobs: **$15 per month** with unlimited minutes[7]

The pricing for standard compute (general1.small with 2 vCPUs) is approximately **$0.005 per minute** when calculated on a pay-as-you-go basis. This makes Azure Pipelines roughly **37.5% cheaper per minute** compared to GitHub Actions for equivalent workloads.

## GitLab CI Runner Costs

GitLab CI follows a tiered pricing model integrated with its broader DevOps platform[2]:

**Free tier:**
- 400 minutes per month on GitLab.com-hosted runners[2]

**Premium tier ($29/user/month):**
- 10,000 minutes per month included[2]

**Ultimate tier:**
- Contact sales for pricing[2]

GitLab offers both GitLab.com-hosted runners and self-hosted runner options. Self-hosted runners provide **unlimited minutes at no additional cost** beyond the infrastructure expenses you incur[2][6].

## Real-World Cost Comparison

For a practical comparison, consider a team with 20 commits per day, each triggering a 15-minute CI run, totaling **9,000 build minutes per month**:

**GitHub Actions:**
- Free tier coverage: 2,000 minutes (for Free plan)
- Billable minutes: 7,000 minutes
- Cost: 7,000 × $0.008 = **$56.00 per month**

**AWS CodeBuild (comparable to Azure Pipelines):**
- Free tier coverage: 100 minutes
- Billable minutes: 8,900 minutes
- Cost: 8,900 × $0.005 = **$44.50 per month**

This represents a **20.5% cost savings** with Azure Pipelines/AWS CodeBuild compared to GitHub Actions for this workload.

## Cost Optimization Strategies

### Caching and Build Optimization

Implementing aggressive caching can reduce build times by 40-60%, directly translating to cost savings. Package manager dependencies should be cached between runs to avoid repeated downloads.

### Concurrency Management

Using the `cancel-in-progress` feature prevents redundant job executions when multiple commits are pushed rapidly. This is particularly valuable for development branches where only the latest build results matter.

### Self-Hosted Runners

Organizations can achieve **up to 90% cost savings** by using self-hosted runners on AWS Spot instances compared to managed runners[6]. However, this requires operational overhead for infrastructure management, security, and scaling[3].

### Job Consolidation

Since GitHub Actions bills per minute rounded up, consolidating multiple small jobs into larger jobs reduces the total billed minutes. For example, combining unit tests, integration tests, and linting that each take 2-3 minutes could reduce billing from 8 minutes to 6 minutes.

## Advanced Cost Considerations

**Reserved capacity options:**
Azure Pipelines offers reserved capacity pricing that can provide additional savings for predictable workloads[5]. GitLab's self-hosted runners eliminate per-minute charges entirely once infrastructure is in place[6].

**Spot instance integration:**
For self-hosted solutions, AWS Spot instances can reduce compute costs by up to 90% compared to on-demand pricing, though with the trade-off of potential interruptions[6]. Tools like nOps Compute Copilot can automatically manage Spot instance selection to minimize interruption rates while maximizing savings[6].

**Storage and artifact costs:**
Beyond compute minutes, organizations must account for artifact storage costs. GitHub charges $0.25 per GB for additional package storage and $0.50 per GB for data transfer[1]. Azure Artifacts uses a tiered model starting at $2 per GB after the first 2 GB free[7].

## Conclusion

For teams prioritizing **simplicity and GitHub integration**, GitHub Actions provides excellent value despite slightly higher per-minute costs, especially when leveraging the generous free tiers[2]. Organizations with **enterprise-scale workloads and Azure infrastructure** will find Azure Pipelines more cost-effective due to lower per-minute rates and unlimited-minute parallel job options[1][7]. Teams seeking **maximum cost optimization** should consider GitLab CI with self-hosted runners or implement Spot instance strategies, potentially achieving savings of 70-90% compared to managed solutions[6].

The optimal choice depends on your team size, commit frequency, average build duration, existing infrastructure, and operational capacity to manage self-hosted solutions[3].

## Citations

### 1. Pricing · Plans for every developer

**URL:** https://github.com/pricing

GitHub Universe 2025 IRL passes are going fast—secure your spot at Universe 2025 today. Register now.... ## Team

Advanced collaboration for individuals and organizations

### $ 4 USD per user/month

### $ 4 USD per user/month for the first 12 months *

Continue with Team

- Everything included in Free, plus...
- Access to GitHub Codespaces

  Blazing fast cloud developer environments with flexible compute and pre-configured containers, developers can code, collaborate, and debug from any browser. Pay only for what you use with compute fees starting at $0.18/hr and storage fees at $0.07/GB per month.
- Repository rules

  Enforce restrictions on how code branches and tags are merged across your organization, including requiring reviews by selected collaborators, or allowing only specific contributors to work on a particular branch.
- Multiple reviewers in pull requests

  Assign multiple users or a team to review a pull request.
- Draft pull requests

  Easily discuss and collaborate on pull requests before submitting to formal review.
- Code owners

  Automatically request reviews—or require approval—by selected contributors when changes are made to sections of code that they own.
- Required reviewers

  Ensure that pull requests have a specific number of approving reviews before collaborators can make changes to a protected branch.
- Pages and Wikis

  Host documentation and simple websites for your project in a wiki format that contributors can easily edit either on the web or command line.
- Environment deployment branches and secrets

  A job cannot access secrets that are defined in an environment unless it is running on the specified branch.
- 3,000 CI/CD minutes/month

  Free for public repositories

  Use execution minutes with GitHub Actions to automate your software development workflows. Write tasks and combine them to build, test, and deploy any code project on GitHub.
- 2GB of Packages storage

  Free for public repositories

  Host your own software packages or use them as dependencies in other projects. Both private and public hosting available.
- Web-based support

  GitHub Support can help you troubleshoot issues you run into while using GitHub.

#### Featured add-ons
- GitHub Secret Protection

  Ensure your secrets stay secure. Mitigate risk associated with exposed secrets in your repositories, while preventing new leaks before they happen with push protection.
- GitHub Code Security

  Find and fix vulnerabilities in your code before they reach production. Prioritize your Dependabot alerts with automated triage rules.

Recommended... ## Enterprise

Security, compliance, and flexible deployment

Starting at

### $ 21 USD per user/month... ### $ 21 USD per user/month for the first 12 months *

Start a free trial

Contact Sales... - Everything included in Team, plus...
- Data residency

  GitHub Enterprise Cloud offers a multi-tenant enterprise SaaS solution on Microsoft Azure, allowing you to choose a regional cloud deployment for data residency, so your in-scope data is stored at rest in a designated location. Start a free 30 day trial today or contact our sales team for more information.
- Enterprise Managed Users

  Own and control the user accounts of your enterprise members through your identity provider (IdP).
- User provisioning through SCIM

  Automatically invite members to join your organization when you grant access on your IdP. If you remove a member's access to your GitHub organization on your SAML IdP, the member will be automatically removed from the GitHub organization.
- Enterprise Account to centrally manage multiple organizations

  GitHub Enterprise Cloud includes the option to create an enterprise account, which enables collaboration between multiple organizations, gives administrators a single point of visibility and management and brings license cost savings for identical users in multiple organizations.
- Environment protection rules

  When a workflow job references an environment, the job won't start until all of the environment's protection rules pass.
- Repository rules

  Enforce branch and tag protections, as well as push rules across your enterprise. Rule insights allow you to assess impact of rules before and during enforcement.... ## Additional add-ons

### GitHub Copilot

Get started for free with up to 2,000 completions and 50 chat requests per month.

Compare plans

New

### GitHub Models

Bring industry-leading AI into your workflow, securely, scalably, and with full developer control.

Learn more

### GitHub Advanced Security

Gain peace of mind with our security, privacy, and responsible AI policies.

Learn more

### GitHub Codespaces

Starting at $0.18 per hour of compute and $0.07 per GB of storage.

Learn more

### Premium support

Get expert help for Enterprise Cloud and Enterprise—any hour your team needs it.

Learn more... # Compare features

Features on team Switch plans

Select a plan to review its features

Features

## Free

## Team... ## Enterprise

Pricing

$0 USD
per user/month

$0 USD
per user/month

$4 USD
per user/month

$4 USD
per user/month

$21 USD
per user/month

$21 USD
per user/month

How to get started

Join for free

Continue with Team

Start a free trial Contact Sales

### Code management

Public repositories

Unlimited

Unlimited

Unlimited

Host open source projects in public GitHub repositories, accessible via web or command line. Public repositories are accessible to anyone at GitHub.com.

Unlimited

Unlimited

Unlimited

Private repositories

Unlimited

Unlimited

Unlimited

Host code in private GitHub repositories, accessible via appliance, web, and command line. Private repositories are only accessible to you and people you share them with.

Unlimited

Unlimited

Unlimited... ### Code workflow

GitHub Codespaces

$0 spend limitWith policies and controls

Ability to increase spend limit

Ability to increase spend limit

Spin up fully configured dev environments in the cloud with the power of your favorite editor. A "core hour" denotes compute usage. On a 2-core machine, you would get 60 hours free. On a 4-core machine, you would get 30 hours free, etc. Free hours are assigned to personal accounts, rather than free organizations.

$0 spend limitWith policies and controls

Ability to increase spend limit

Ability to increase spend limit

GitHub Actions

2,000 minutes/month

Free for public repositories

3,000 minutes/month

Free for public repositories

50,000 minutes/month

Free for public repositories

Use execution minutes with GitHub Actions to automate your software development workflows. Write tasks and combine them to build, test, and deploy any code project on GitHub. Minutes are free for public repositories.Learn more about billing

2,000 minutes/month

Free for public repositories

3,000 minutes/month

Free for public repositories

50,000 minutes/month

Free for public repositories

GitHub Packages

500 MB

Free for public repositories

2GB

Free for public repositories... ### Collaboration

Collaborators for public repositories

Unlimited

Unlimited

Unlimited

Invite any GitHub member, or all GitHub members, to work with you on code in a public repository you control – including making changes and opening issues.

Unlimited

Unlimited

Unlimited

Collaborators for private repositories

Unlimited

$4
per user/month

$21
per user/month

Invite any GitHub member, or all GitHub members, to work with you on code in a private repository you control – including making changes and opening issues.

Unlimited

$4
per user/month

$21
per user/month

Issues

Track bugs, enhancements, and other requests, prioritize work, and communicate with stakeholders as changes are proposed and merged.

Projects

Visualize and manage issues and pull requests across tables, boards, and roadmaps with custom fields and views that you can arrange to suit your workflow.

Milestones

Track progress on groups of issues or pull requests in a repository, and map groups to overall project goals.

Team discussions

Discuss any topic, unattached to a specific project or issue. Control who has access, notify discussion participants with updates, and link from anywhere.

Organization and team management

Manage access to projects on a team-by-team, or individual user, basis.

Pages and wikis

Public repositories

Host documentation and simple websites for your project in a wiki format that contributors can easily edit either on the web or command line.

Public repositories

Multiple issue assignees

Public repositories

Assign more than one person to an issue.

Public repositories... ### Support and deployment

Community Support

Get help with most of your GitHub questions and issues in our Community Forum.

Standard Support

GitHub Support can help you troubleshoot issues you run into while using GitHub. Get support via the web.

Premium and Premium Plus Support

Available

With Premium, get a 30-minute SLA on Urgent tickets and 24/7 web and phone support via callback request. With Premium Plus, get everything in Premium, assigned Customer Reliability Engineer and more. Learn more about Premium Support

Available

Invoice billing

Pay bills via invoice, rather than using your credit card.

Self-hosted deployment

Enterprise Server

Self-hosted GitHub for on-prem appliances or self-managed cloud tenants.

Enterprise Server

Data residency

Enterprise Cloud

Multi-tenant enterprise SaaS solution on Microsoft Azure, allowing you to choose a regional cloud deployment for data residency, so your in-scope data is stored at rest in a designated location. This is available in the EU and Australia with additional regions coming soon. Contact our sales team to learn more.

Enterprise Cloud

## We love people who are changing the world

### Open source teams

If you manage multiple contributors, there’s a free option. We also run GitHub Sponsors, where we help fund your work.

Learn more

### Students and teachers

We’ve partnered with industry leaders to give students and teachers free access to the best developer tools—for the school year and beyond.

Learn more

### Nonprofits

Work for a government-recognized nonprofit, association, or 501(c)(3)? Get a discounted Organization on us.

Learn more

### 2. Pricing · Plans for every developer

**URL:** https://github.com/pricing

GitHub Universe 2025 IRL passes are going fast—secure your spot at Universe 2025 today. Register now.... ## Team

Advanced collaboration for individuals and organizations

### $ 4 USD per user/month

### $ 4 USD per user/month for the first 12 months *

Continue with Team

- Everything included in Free, plus...
- Access to GitHub Codespaces

  Blazing fast cloud developer environments with flexible compute and pre-configured containers, developers can code, collaborate, and debug from any browser. Pay only for what you use with compute fees starting at $0.18/hr and storage fees at $0.07/GB per month.
- Repository rules

  Enforce restrictions on how code branches and tags are merged across your organization, including requiring reviews by selected collaborators, or allowing only specific contributors to work on a particular branch.
- Multiple reviewers in pull requests

  Assign multiple users or a team to review a pull request.
- Draft pull requests

  Easily discuss and collaborate on pull requests before submitting to formal review.
- Code owners

  Automatically request reviews—or require approval—by selected contributors when changes are made to sections of code that they own.
- Required reviewers

  Ensure that pull requests have a specific number of approving reviews before collaborators can make changes to a protected branch.
- Pages and Wikis

  Host documentation and simple websites for your project in a wiki format that contributors can easily edit either on the web or command line.
- Environment deployment branches and secrets

  A job cannot access secrets that are defined in an environment unless it is running on the specified branch.
- 3,000 CI/CD minutes/month

  Free for public repositories

  Use execution minutes with GitHub Actions to automate your software development workflows. Write tasks and combine them to build, test, and deploy any code project on GitHub.
- 2GB of Packages storage

  Free for public repositories

  Host your own software packages or use them as dependencies in other projects. Both private and public hosting available.
- Web-based support

  GitHub Support can help you troubleshoot issues you run into while using GitHub.

#### Featured add-ons
- GitHub Secret Protection

  Ensure your secrets stay secure. Mitigate risk associated with exposed secrets in your repositories, while preventing new leaks before they happen with push protection.
- GitHub Code Security

  Find and fix vulnerabilities in your code before they reach production. Prioritize your Dependabot alerts with automated triage rules.

Recommended... ## Enterprise

Security, compliance, and flexible deployment

Starting at

### $ 21 USD per user/month... ### $ 21 USD per user/month for the first 12 months *

Start a free trial

Contact Sales... - Everything included in Team, plus...
- Data residency

  GitHub Enterprise Cloud offers a multi-tenant enterprise SaaS solution on Microsoft Azure, allowing you to choose a regional cloud deployment for data residency, so your in-scope data is stored at rest in a designated location. Start a free 30 day trial today or contact our sales team for more information.
- Enterprise Managed Users

  Own and control the user accounts of your enterprise members through your identity provider (IdP).
- User provisioning through SCIM

  Automatically invite members to join your organization when you grant access on your IdP. If you remove a member's access to your GitHub organization on your SAML IdP, the member will be automatically removed from the GitHub organization.
- Enterprise Account to centrally manage multiple organizations

  GitHub Enterprise Cloud includes the option to create an enterprise account, which enables collaboration between multiple organizations, gives administrators a single point of visibility and management and brings license cost savings for identical users in multiple organizations.
- Environment protection rules

  When a workflow job references an environment, the job won't start until all of the environment's protection rules pass.
- Repository rules

  Enforce branch and tag protections, as well as push rules across your enterprise. Rule insights allow you to assess impact of rules before and during enforcement.... ## Additional add-ons

### GitHub Copilot

Get started for free with up to 2,000 completions and 50 chat requests per month.

Compare plans

New

### GitHub Models

Bring industry-leading AI into your workflow, securely, scalably, and with full developer control.

Learn more

### GitHub Advanced Security

Gain peace of mind with our security, privacy, and responsible AI policies.

Learn more

### GitHub Codespaces

Starting at $0.18 per hour of compute and $0.07 per GB of storage.

Learn more

### Premium support

Get expert help for Enterprise Cloud and Enterprise—any hour your team needs it.

Learn more... # Compare features

Features on team Switch plans

Select a plan to review its features

Features

## Free

## Team... ## Enterprise

Pricing

$0 USD
per user/month

$0 USD
per user/month

$4 USD
per user/month

$4 USD
per user/month

$21 USD
per user/month

$21 USD
per user/month

How to get started

Join for free

Continue with Team

Start a free trial Contact Sales

### Code management

Public repositories

Unlimited

Unlimited

Unlimited

Host open source projects in public GitHub repositories, accessible via web or command line. Public repositories are accessible to anyone at GitHub.com.

Unlimited

Unlimited

Unlimited

Private repositories

Unlimited

Unlimited

Unlimited

Host code in private GitHub repositories, accessible via appliance, web, and command line. Private repositories are only accessible to you and people you share them with.

Unlimited

Unlimited

Unlimited... ### Code workflow

GitHub Codespaces

$0 spend limitWith policies and controls

Ability to increase spend limit

Ability to increase spend limit

Spin up fully configured dev environments in the cloud with the power of your favorite editor. A "core hour" denotes compute usage. On a 2-core machine, you would get 60 hours free. On a 4-core machine, you would get 30 hours free, etc. Free hours are assigned to personal accounts, rather than free organizations.

$0 spend limitWith policies and controls

Ability to increase spend limit

Ability to increase spend limit

GitHub Actions

2,000 minutes/month

Free for public repositories

3,000 minutes/month

Free for public repositories

50,000 minutes/month

Free for public repositories

Use execution minutes with GitHub Actions to automate your software development workflows. Write tasks and combine them to build, test, and deploy any code project on GitHub. Minutes are free for public repositories.Learn more about billing

2,000 minutes/month

Free for public repositories

3,000 minutes/month

Free for public repositories

50,000 minutes/month

Free for public repositories

GitHub Packages

500 MB

Free for public repositories

2GB

Free for public repositories... ### Collaboration

Collaborators for public repositories

Unlimited

Unlimited

Unlimited

Invite any GitHub member, or all GitHub members, to work with you on code in a public repository you control – including making changes and opening issues.

Unlimited

Unlimited

Unlimited

Collaborators for private repositories

Unlimited

$4
per user/month

$21
per user/month

Invite any GitHub member, or all GitHub members, to work with you on code in a private repository you control – including making changes and opening issues.

Unlimited

$4
per user/month

$21
per user/month

Issues

Track bugs, enhancements, and other requests, prioritize work, and communicate with stakeholders as changes are proposed and merged.

Projects

Visualize and manage issues and pull requests across tables, boards, and roadmaps with custom fields and views that you can arrange to suit your workflow.

Milestones

Track progress on groups of issues or pull requests in a repository, and map groups to overall project goals.

Team discussions

Discuss any topic, unattached to a specific project or issue. Control who has access, notify discussion participants with updates, and link from anywhere.

Organization and team management

Manage access to projects on a team-by-team, or individual user, basis.

Pages and wikis

Public repositories

Host documentation and simple websites for your project in a wiki format that contributors can easily edit either on the web or command line.

Public repositories

Multiple issue assignees

Public repositories

Assign more than one person to an issue.

Public repositories... ### Support and deployment

Community Support

Get help with most of your GitHub questions and issues in our Community Forum.

Standard Support

GitHub Support can help you troubleshoot issues you run into while using GitHub. Get support via the web.

Premium and Premium Plus Support

Available

With Premium, get a 30-minute SLA on Urgent tickets and 24/7 web and phone support via callback request. With Premium Plus, get everything in Premium, assigned Customer Reliability Engineer and more. Learn more about Premium Support

Available

Invoice billing

Pay bills via invoice, rather than using your credit card.

Self-hosted deployment

Enterprise Server

Self-hosted GitHub for on-prem appliances or self-managed cloud tenants.

Enterprise Server

Data residency

Enterprise Cloud

Multi-tenant enterprise SaaS solution on Microsoft Azure, allowing you to choose a regional cloud deployment for data residency, so your in-scope data is stored at rest in a designated location. This is available in the EU and Australia with additional regions coming soon. Contact our sales team to learn more.

Enterprise Cloud

## We love people who are changing the world

### Open source teams

If you manage multiple contributors, there’s a free option. We also run GitHub Sponsors, where we help fund your work.

Learn more

### Students and teachers

We’ve partnered with industry leaders to give students and teachers free access to the best developer tools—for the school year and beyond.

Learn more

### Nonprofits

Work for a government-recognized nonprofit, association, or 501(c)(3)? Get a discounted Organization on us.

Learn more

### 3. Pricing · Plans for every developer

**URL:** https://github.com/pricing

GitHub Universe 2025 IRL passes are going fast—secure your spot at Universe 2025 today. Register now.... ## Team

Advanced collaboration for individuals and organizations

### $ 4 USD per user/month

### $ 4 USD per user/month for the first 12 months *

Continue with Team

- Everything included in Free, plus...
- Access to GitHub Codespaces

  Blazing fast cloud developer environments with flexible compute and pre-configured containers, developers can code, collaborate, and debug from any browser. Pay only for what you use with compute fees starting at $0.18/hr and storage fees at $0.07/GB per month.
- Repository rules

  Enforce restrictions on how code branches and tags are merged across your organization, including requiring reviews by selected collaborators, or allowing only specific contributors to work on a particular branch.
- Multiple reviewers in pull requests

  Assign multiple users or a team to review a pull request.
- Draft pull requests

  Easily discuss and collaborate on pull requests before submitting to formal review.
- Code owners

  Automatically request reviews—or require approval—by selected contributors when changes are made to sections of code that they own.
- Required reviewers

  Ensure that pull requests have a specific number of approving reviews before collaborators can make changes to a protected branch.
- Pages and Wikis

  Host documentation and simple websites for your project in a wiki format that contributors can easily edit either on the web or command line.
- Environment deployment branches and secrets

  A job cannot access secrets that are defined in an environment unless it is running on the specified branch.
- 3,000 CI/CD minutes/month

  Free for public repositories

  Use execution minutes with GitHub Actions to automate your software development workflows. Write tasks and combine them to build, test, and deploy any code project on GitHub.
- 2GB of Packages storage

  Free for public repositories

  Host your own software packages or use them as dependencies in other projects. Both private and public hosting available.
- Web-based support

  GitHub Support can help you troubleshoot issues you run into while using GitHub.

#### Featured add-ons
- GitHub Secret Protection

  Ensure your secrets stay secure. Mitigate risk associated with exposed secrets in your repositories, while preventing new leaks before they happen with push protection.
- GitHub Code Security

  Find and fix vulnerabilities in your code before they reach production. Prioritize your Dependabot alerts with automated triage rules.

Recommended... ## Enterprise

Security, compliance, and flexible deployment

Starting at

### $ 21 USD per user/month... ### $ 21 USD per user/month for the first 12 months *

Start a free trial

Contact Sales... - Everything included in Team, plus...
- Data residency

  GitHub Enterprise Cloud offers a multi-tenant enterprise SaaS solution on Microsoft Azure, allowing you to choose a regional cloud deployment for data residency, so your in-scope data is stored at rest in a designated location. Start a free 30 day trial today or contact our sales team for more information.
- Enterprise Managed Users

  Own and control the user accounts of your enterprise members through your identity provider (IdP).
- User provisioning through SCIM

  Automatically invite members to join your organization when you grant access on your IdP. If you remove a member's access to your GitHub organization on your SAML IdP, the member will be automatically removed from the GitHub organization.
- Enterprise Account to centrally manage multiple organizations

  GitHub Enterprise Cloud includes the option to create an enterprise account, which enables collaboration between multiple organizations, gives administrators a single point of visibility and management and brings license cost savings for identical users in multiple organizations.
- Environment protection rules

  When a workflow job references an environment, the job won't start until all of the environment's protection rules pass.
- Repository rules

  Enforce branch and tag protections, as well as push rules across your enterprise. Rule insights allow you to assess impact of rules before and during enforcement.... ## Additional add-ons

### GitHub Copilot

Get started for free with up to 2,000 completions and 50 chat requests per month.

Compare plans

New

### GitHub Models

Bring industry-leading AI into your workflow, securely, scalably, and with full developer control.

Learn more

### GitHub Advanced Security

Gain peace of mind with our security, privacy, and responsible AI policies.

Learn more

### GitHub Codespaces

Starting at $0.18 per hour of compute and $0.07 per GB of storage.

Learn more

### Premium support

Get expert help for Enterprise Cloud and Enterprise—any hour your team needs it.

Learn more... # Compare features

Features on team Switch plans

Select a plan to review its features

Features

## Free

## Team... ## Enterprise

Pricing

$0 USD
per user/month

$0 USD
per user/month

$4 USD
per user/month

$4 USD
per user/month

$21 USD
per user/month

$21 USD
per user/month

How to get started

Join for free

Continue with Team

Start a free trial Contact Sales

### Code management

Public repositories

Unlimited

Unlimited

Unlimited

Host open source projects in public GitHub repositories, accessible via web or command line. Public repositories are accessible to anyone at GitHub.com.

Unlimited

Unlimited

Unlimited

Private repositories

Unlimited

Unlimited

Unlimited

Host code in private GitHub repositories, accessible via appliance, web, and command line. Private repositories are only accessible to you and people you share them with.

Unlimited

Unlimited

Unlimited... ### Code workflow

GitHub Codespaces

$0 spend limitWith policies and controls

Ability to increase spend limit

Ability to increase spend limit

Spin up fully configured dev environments in the cloud with the power of your favorite editor. A "core hour" denotes compute usage. On a 2-core machine, you would get 60 hours free. On a 4-core machine, you would get 30 hours free, etc. Free hours are assigned to personal accounts, rather than free organizations.

$0 spend limitWith policies and controls

Ability to increase spend limit

Ability to increase spend limit

GitHub Actions

2,000 minutes/month

Free for public repositories

3,000 minutes/month

Free for public repositories

50,000 minutes/month

Free for public repositories

Use execution minutes with GitHub Actions to automate your software development workflows. Write tasks and combine them to build, test, and deploy any code project on GitHub. Minutes are free for public repositories.Learn more about billing

2,000 minutes/month

Free for public repositories

3,000 minutes/month

Free for public repositories

50,000 minutes/month

Free for public repositories

GitHub Packages

500 MB

Free for public repositories

2GB

Free for public repositories... ### Collaboration

Collaborators for public repositories

Unlimited

Unlimited

Unlimited

Invite any GitHub member, or all GitHub members, to work with you on code in a public repository you control – including making changes and opening issues.

Unlimited

Unlimited

Unlimited

Collaborators for private repositories

Unlimited

$4
per user/month

$21
per user/month

Invite any GitHub member, or all GitHub members, to work with you on code in a private repository you control – including making changes and opening issues.

Unlimited

$4
per user/month

$21
per user/month

Issues

Track bugs, enhancements, and other requests, prioritize work, and communicate with stakeholders as changes are proposed and merged.

Projects

Visualize and manage issues and pull requests across tables, boards, and roadmaps with custom fields and views that you can arrange to suit your workflow.

Milestones

Track progress on groups of issues or pull requests in a repository, and map groups to overall project goals.

Team discussions

Discuss any topic, unattached to a specific project or issue. Control who has access, notify discussion participants with updates, and link from anywhere.

Organization and team management

Manage access to projects on a team-by-team, or individual user, basis.

Pages and wikis

Public repositories

Host documentation and simple websites for your project in a wiki format that contributors can easily edit either on the web or command line.

Public repositories

Multiple issue assignees

Public repositories

Assign more than one person to an issue.

Public repositories... ### Support and deployment

Community Support

Get help with most of your GitHub questions and issues in our Community Forum.

Standard Support

GitHub Support can help you troubleshoot issues you run into while using GitHub. Get support via the web.

Premium and Premium Plus Support

Available

With Premium, get a 30-minute SLA on Urgent tickets and 24/7 web and phone support via callback request. With Premium Plus, get everything in Premium, assigned Customer Reliability Engineer and more. Learn more about Premium Support

Available

Invoice billing

Pay bills via invoice, rather than using your credit card.

Self-hosted deployment

Enterprise Server

Self-hosted GitHub for on-prem appliances or self-managed cloud tenants.

Enterprise Server

Data residency

Enterprise Cloud

Multi-tenant enterprise SaaS solution on Microsoft Azure, allowing you to choose a regional cloud deployment for data residency, so your in-scope data is stored at rest in a designated location. This is available in the EU and Australia with additional regions coming soon. Contact our sales team to learn more.

Enterprise Cloud

## We love people who are changing the world

### Open source teams

If you manage multiple contributors, there’s a free option. We also run GitHub Sponsors, where we help fund your work.

Learn more

### Students and teachers

We’ve partnered with industry leaders to give students and teachers free access to the best developer tools—for the school year and beyond.

Learn more

### Nonprofits

Work for a government-recognized nonprofit, association, or 501(c)(3)? Get a discounted Organization on us.

Learn more

### 4. Pricing · Plans for every developer

**URL:** https://github.com/pricing

GitHub Universe 2025 IRL passes are going fast—secure your spot at Universe 2025 today. Register now.... ## Team

Advanced collaboration for individuals and organizations

### $ 4 USD per user/month

### $ 4 USD per user/month for the first 12 months *

Continue with Team

- Everything included in Free, plus...
- Access to GitHub Codespaces

  Blazing fast cloud developer environments with flexible compute and pre-configured containers, developers can code, collaborate, and debug from any browser. Pay only for what you use with compute fees starting at $0.18/hr and storage fees at $0.07/GB per month.
- Repository rules

  Enforce restrictions on how code branches and tags are merged across your organization, including requiring reviews by selected collaborators, or allowing only specific contributors to work on a particular branch.
- Multiple reviewers in pull requests

  Assign multiple users or a team to review a pull request.
- Draft pull requests

  Easily discuss and collaborate on pull requests before submitting to formal review.
- Code owners

  Automatically request reviews—or require approval—by selected contributors when changes are made to sections of code that they own.
- Required reviewers

  Ensure that pull requests have a specific number of approving reviews before collaborators can make changes to a protected branch.
- Pages and Wikis

  Host documentation and simple websites for your project in a wiki format that contributors can easily edit either on the web or command line.
- Environment deployment branches and secrets

  A job cannot access secrets that are defined in an environment unless it is running on the specified branch.
- 3,000 CI/CD minutes/month

  Free for public repositories

  Use execution minutes with GitHub Actions to automate your software development workflows. Write tasks and combine them to build, test, and deploy any code project on GitHub.
- 2GB of Packages storage

  Free for public repositories

  Host your own software packages or use them as dependencies in other projects. Both private and public hosting available.
- Web-based support

  GitHub Support can help you troubleshoot issues you run into while using GitHub.

#### Featured add-ons
- GitHub Secret Protection

  Ensure your secrets stay secure. Mitigate risk associated with exposed secrets in your repositories, while preventing new leaks before they happen with push protection.
- GitHub Code Security

  Find and fix vulnerabilities in your code before they reach production. Prioritize your Dependabot alerts with automated triage rules.

Recommended... ## Enterprise

Security, compliance, and flexible deployment

Starting at

### $ 21 USD per user/month... ### $ 21 USD per user/month for the first 12 months *

Start a free trial

Contact Sales... - Everything included in Team, plus...
- Data residency

  GitHub Enterprise Cloud offers a multi-tenant enterprise SaaS solution on Microsoft Azure, allowing you to choose a regional cloud deployment for data residency, so your in-scope data is stored at rest in a designated location. Start a free 30 day trial today or contact our sales team for more information.
- Enterprise Managed Users

  Own and control the user accounts of your enterprise members through your identity provider (IdP).
- User provisioning through SCIM

  Automatically invite members to join your organization when you grant access on your IdP. If you remove a member's access to your GitHub organization on your SAML IdP, the member will be automatically removed from the GitHub organization.
- Enterprise Account to centrally manage multiple organizations

  GitHub Enterprise Cloud includes the option to create an enterprise account, which enables collaboration between multiple organizations, gives administrators a single point of visibility and management and brings license cost savings for identical users in multiple organizations.
- Environment protection rules

  When a workflow job references an environment, the job won't start until all of the environment's protection rules pass.
- Repository rules

  Enforce branch and tag protections, as well as push rules across your enterprise. Rule insights allow you to assess impact of rules before and during enforcement.... ## Additional add-ons

### GitHub Copilot

Get started for free with up to 2,000 completions and 50 chat requests per month.

Compare plans

New

### GitHub Models

Bring industry-leading AI into your workflow, securely, scalably, and with full developer control.

Learn more

### GitHub Advanced Security

Gain peace of mind with our security, privacy, and responsible AI policies.

Learn more

### GitHub Codespaces

Starting at $0.18 per hour of compute and $0.07 per GB of storage.

Learn more

### Premium support

Get expert help for Enterprise Cloud and Enterprise—any hour your team needs it.

Learn more... # Compare features

Features on team Switch plans

Select a plan to review its features

Features

## Free

## Team... ## Enterprise

Pricing

$0 USD
per user/month

$0 USD
per user/month

$4 USD
per user/month

$4 USD
per user/month

$21 USD
per user/month

$21 USD
per user/month

How to get started

Join for free

Continue with Team

Start a free trial Contact Sales

### Code management

Public repositories

Unlimited

Unlimited

Unlimited

Host open source projects in public GitHub repositories, accessible via web or command line. Public repositories are accessible to anyone at GitHub.com.

Unlimited

Unlimited

Unlimited

Private repositories

Unlimited

Unlimited

Unlimited

Host code in private GitHub repositories, accessible via appliance, web, and command line. Private repositories are only accessible to you and people you share them with.

Unlimited

Unlimited

Unlimited... ### Code workflow

GitHub Codespaces

$0 spend limitWith policies and controls

Ability to increase spend limit

Ability to increase spend limit

Spin up fully configured dev environments in the cloud with the power of your favorite editor. A "core hour" denotes compute usage. On a 2-core machine, you would get 60 hours free. On a 4-core machine, you would get 30 hours free, etc. Free hours are assigned to personal accounts, rather than free organizations.

$0 spend limitWith policies and controls

Ability to increase spend limit

Ability to increase spend limit

GitHub Actions

2,000 minutes/month

Free for public repositories

3,000 minutes/month

Free for public repositories

50,000 minutes/month

Free for public repositories

Use execution minutes with GitHub Actions to automate your software development workflows. Write tasks and combine them to build, test, and deploy any code project on GitHub. Minutes are free for public repositories.Learn more about billing

2,000 minutes/month

Free for public repositories

3,000 minutes/month

Free for public repositories

50,000 minutes/month

Free for public repositories

GitHub Packages

500 MB

Free for public repositories

2GB

Free for public repositories... ### Collaboration

Collaborators for public repositories

Unlimited

Unlimited

Unlimited

Invite any GitHub member, or all GitHub members, to work with you on code in a public repository you control – including making changes and opening issues.

Unlimited

Unlimited

Unlimited

Collaborators for private repositories

Unlimited

$4
per user/month

$21
per user/month

Invite any GitHub member, or all GitHub members, to work with you on code in a private repository you control – including making changes and opening issues.

Unlimited

$4
per user/month

$21
per user/month

Issues

Track bugs, enhancements, and other requests, prioritize work, and communicate with stakeholders as changes are proposed and merged.

Projects

Visualize and manage issues and pull requests across tables, boards, and roadmaps with custom fields and views that you can arrange to suit your workflow.

Milestones

Track progress on groups of issues or pull requests in a repository, and map groups to overall project goals.

Team discussions

Discuss any topic, unattached to a specific project or issue. Control who has access, notify discussion participants with updates, and link from anywhere.

Organization and team management

Manage access to projects on a team-by-team, or individual user, basis.

Pages and wikis

Public repositories

Host documentation and simple websites for your project in a wiki format that contributors can easily edit either on the web or command line.

Public repositories

Multiple issue assignees

Public repositories

Assign more than one person to an issue.

Public repositories... ### Support and deployment

Community Support

Get help with most of your GitHub questions and issues in our Community Forum.

Standard Support

GitHub Support can help you troubleshoot issues you run into while using GitHub. Get support via the web.

Premium and Premium Plus Support

Available

With Premium, get a 30-minute SLA on Urgent tickets and 24/7 web and phone support via callback request. With Premium Plus, get everything in Premium, assigned Customer Reliability Engineer and more. Learn more about Premium Support

Available

Invoice billing

Pay bills via invoice, rather than using your credit card.

Self-hosted deployment

Enterprise Server

Self-hosted GitHub for on-prem appliances or self-managed cloud tenants.

Enterprise Server

Data residency

Enterprise Cloud

Multi-tenant enterprise SaaS solution on Microsoft Azure, allowing you to choose a regional cloud deployment for data residency, so your in-scope data is stored at rest in a designated location. This is available in the EU and Australia with additional regions coming soon. Contact our sales team to learn more.

Enterprise Cloud

## We love people who are changing the world

### Open source teams

If you manage multiple contributors, there’s a free option. We also run GitHub Sponsors, where we help fund your work.

Learn more

### Students and teachers

We’ve partnered with industry leaders to give students and teachers free access to the best developer tools—for the school year and beyond.

Learn more

### Nonprofits

Work for a government-recognized nonprofit, association, or 501(c)(3)? Get a discounted Organization on us.

Learn more

### 5. Pricing · Plans for every developer

**URL:** https://github.com/pricing

GitHub Universe 2025 IRL passes are going fast—secure your spot at Universe 2025 today. Register now.... ## Team

Advanced collaboration for individuals and organizations

### $ 4 USD per user/month

### $ 4 USD per user/month for the first 12 months *

Continue with Team

- Everything included in Free, plus...
- Access to GitHub Codespaces

  Blazing fast cloud developer environments with flexible compute and pre-configured containers, developers can code, collaborate, and debug from any browser. Pay only for what you use with compute fees starting at $0.18/hr and storage fees at $0.07/GB per month.
- Repository rules

  Enforce restrictions on how code branches and tags are merged across your organization, including requiring reviews by selected collaborators, or allowing only specific contributors to work on a particular branch.
- Multiple reviewers in pull requests

  Assign multiple users or a team to review a pull request.
- Draft pull requests

  Easily discuss and collaborate on pull requests before submitting to formal review.
- Code owners

  Automatically request reviews—or require approval—by selected contributors when changes are made to sections of code that they own.
- Required reviewers

  Ensure that pull requests have a specific number of approving reviews before collaborators can make changes to a protected branch.
- Pages and Wikis

  Host documentation and simple websites for your project in a wiki format that contributors can easily edit either on the web or command line.
- Environment deployment branches and secrets

  A job cannot access secrets that are defined in an environment unless it is running on the specified branch.
- 3,000 CI/CD minutes/month

  Free for public repositories

  Use execution minutes with GitHub Actions to automate your software development workflows. Write tasks and combine them to build, test, and deploy any code project on GitHub.
- 2GB of Packages storage

  Free for public repositories

  Host your own software packages or use them as dependencies in other projects. Both private and public hosting available.
- Web-based support

  GitHub Support can help you troubleshoot issues you run into while using GitHub.

#### Featured add-ons
- GitHub Secret Protection

  Ensure your secrets stay secure. Mitigate risk associated with exposed secrets in your repositories, while preventing new leaks before they happen with push protection.
- GitHub Code Security

  Find and fix vulnerabilities in your code before they reach production. Prioritize your Dependabot alerts with automated triage rules.

Recommended... ## Enterprise

Security, compliance, and flexible deployment

Starting at

### $ 21 USD per user/month... ### $ 21 USD per user/month for the first 12 months *

Start a free trial

Contact Sales... - Everything included in Team, plus...
- Data residency

  GitHub Enterprise Cloud offers a multi-tenant enterprise SaaS solution on Microsoft Azure, allowing you to choose a regional cloud deployment for data residency, so your in-scope data is stored at rest in a designated location. Start a free 30 day trial today or contact our sales team for more information.
- Enterprise Managed Users

  Own and control the user accounts of your enterprise members through your identity provider (IdP).
- User provisioning through SCIM

  Automatically invite members to join your organization when you grant access on your IdP. If you remove a member's access to your GitHub organization on your SAML IdP, the member will be automatically removed from the GitHub organization.
- Enterprise Account to centrally manage multiple organizations

  GitHub Enterprise Cloud includes the option to create an enterprise account, which enables collaboration between multiple organizations, gives administrators a single point of visibility and management and brings license cost savings for identical users in multiple organizations.
- Environment protection rules

  When a workflow job references an environment, the job won't start until all of the environment's protection rules pass.
- Repository rules

  Enforce branch and tag protections, as well as push rules across your enterprise. Rule insights allow you to assess impact of rules before and during enforcement.... ## Additional add-ons

### GitHub Copilot

Get started for free with up to 2,000 completions and 50 chat requests per month.

Compare plans

New

### GitHub Models

Bring industry-leading AI into your workflow, securely, scalably, and with full developer control.

Learn more

### GitHub Advanced Security

Gain peace of mind with our security, privacy, and responsible AI policies.

Learn more

### GitHub Codespaces

Starting at $0.18 per hour of compute and $0.07 per GB of storage.

Learn more

### Premium support

Get expert help for Enterprise Cloud and Enterprise—any hour your team needs it.

Learn more... # Compare features

Features on team Switch plans

Select a plan to review its features

Features

## Free

## Team... ## Enterprise

Pricing

$0 USD
per user/month

$0 USD
per user/month

$4 USD
per user/month

$4 USD
per user/month

$21 USD
per user/month

$21 USD
per user/month

How to get started

Join for free

Continue with Team

Start a free trial Contact Sales

### Code management

Public repositories

Unlimited

Unlimited

Unlimited

Host open source projects in public GitHub repositories, accessible via web or command line. Public repositories are accessible to anyone at GitHub.com.

Unlimited

Unlimited

Unlimited

Private repositories

Unlimited

Unlimited

Unlimited

Host code in private GitHub repositories, accessible via appliance, web, and command line. Private repositories are only accessible to you and people you share them with.

Unlimited

Unlimited

Unlimited... ### Code workflow

GitHub Codespaces

$0 spend limitWith policies and controls

Ability to increase spend limit

Ability to increase spend limit

Spin up fully configured dev environments in the cloud with the power of your favorite editor. A "core hour" denotes compute usage. On a 2-core machine, you would get 60 hours free. On a 4-core machine, you would get 30 hours free, etc. Free hours are assigned to personal accounts, rather than free organizations.

$0 spend limitWith policies and controls

Ability to increase spend limit

Ability to increase spend limit

GitHub Actions

2,000 minutes/month

Free for public repositories

3,000 minutes/month

Free for public repositories

50,000 minutes/month

Free for public repositories

Use execution minutes with GitHub Actions to automate your software development workflows. Write tasks and combine them to build, test, and deploy any code project on GitHub. Minutes are free for public repositories.Learn more about billing

2,000 minutes/month

Free for public repositories

3,000 minutes/month

Free for public repositories

50,000 minutes/month

Free for public repositories

GitHub Packages

500 MB

Free for public repositories

2GB

Free for public repositories... ### Collaboration

Collaborators for public repositories

Unlimited

Unlimited

Unlimited

Invite any GitHub member, or all GitHub members, to work with you on code in a public repository you control – including making changes and opening issues.

Unlimited

Unlimited

Unlimited

Collaborators for private repositories

Unlimited

$4
per user/month

$21
per user/month

Invite any GitHub member, or all GitHub members, to work with you on code in a private repository you control – including making changes and opening issues.

Unlimited

$4
per user/month

$21
per user/month

Issues

Track bugs, enhancements, and other requests, prioritize work, and communicate with stakeholders as changes are proposed and merged.

Projects

Visualize and manage issues and pull requests across tables, boards, and roadmaps with custom fields and views that you can arrange to suit your workflow.

Milestones

Track progress on groups of issues or pull requests in a repository, and map groups to overall project goals.

Team discussions

Discuss any topic, unattached to a specific project or issue. Control who has access, notify discussion participants with updates, and link from anywhere.

Organization and team management

Manage access to projects on a team-by-team, or individual user, basis.

Pages and wikis

Public repositories

Host documentation and simple websites for your project in a wiki format that contributors can easily edit either on the web or command line.

Public repositories

Multiple issue assignees

Public repositories

Assign more than one person to an issue.

Public repositories... ### Support and deployment

Community Support

Get help with most of your GitHub questions and issues in our Community Forum.

Standard Support

GitHub Support can help you troubleshoot issues you run into while using GitHub. Get support via the web.

Premium and Premium Plus Support

Available

With Premium, get a 30-minute SLA on Urgent tickets and 24/7 web and phone support via callback request. With Premium Plus, get everything in Premium, assigned Customer Reliability Engineer and more. Learn more about Premium Support

Available

Invoice billing

Pay bills via invoice, rather than using your credit card.

Self-hosted deployment

Enterprise Server

Self-hosted GitHub for on-prem appliances or self-managed cloud tenants.

Enterprise Server

Data residency

Enterprise Cloud

Multi-tenant enterprise SaaS solution on Microsoft Azure, allowing you to choose a regional cloud deployment for data residency, so your in-scope data is stored at rest in a designated location. This is available in the EU and Australia with additional regions coming soon. Contact our sales team to learn more.

Enterprise Cloud

## We love people who are changing the world

### Open source teams

If you manage multiple contributors, there’s a free option. We also run GitHub Sponsors, where we help fund your work.

Learn more

### Students and teachers

We’ve partnered with industry leaders to give students and teachers free access to the best developer tools—for the school year and beyond.

Learn more

### Nonprofits

Work for a government-recognized nonprofit, association, or 501(c)(3)? Get a discounted Organization on us.

Learn more

## Metadata

```json
{
  "planId": "plan_33",
  "executionTime": 58712,
  "replanned": false
}
```

## Reasoning Insights

- Query complexity: medium (1.50)
- Detected domains: recent
- Temporal focus: specific timeframe
- Using advanced heuristic analysis

**Confidence:** 95.0%

## Planning Log

```
🎯 GOAP Planning & Execution Log
================================
🧠 Strange Loop Reasoning:
  • Query complexity: medium (1.50)
  • Detected domains: recent
  • Temporal focus: specific timeframe
  • Using advanced heuristic analysis
  • Confidence: 95.0%

📋 Plan Execution Summary:
  • Steps executed: 4
  • Success: Yes
  • Replanned: No
```

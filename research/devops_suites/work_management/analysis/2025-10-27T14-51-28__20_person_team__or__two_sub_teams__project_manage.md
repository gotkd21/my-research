# Search Results

**Query:** "20 person team" OR "two sub-teams" project management GitHub Projects Azure Boards GitLab Issues work management sufficient adequate limitations
**Date:** 2025-10-27T14:51:28.866Z

## Answer

Managing a 20-person team or two sub-teams involves effective project management tools and strategies. Here's a detailed overview of how GitHub Projects, Azure Boards, and GitLab Issues can be used for work management, along with their adequacies and limitations.

## GitHub Projects

**Adequacies:**
- **Flexibility and Customization:** GitHub Projects allow for creating custom boards that can be tailored to specific workflows, such as Kanban or Scrum. These boards can track issues, pull requests, and ideas across multiple repositories, making them suitable for managing complex projects[6].
- **Integration with GitHub Issues:** Projects can seamlessly integrate with GitHub Issues, allowing for easy tracking and management of tasks directly within the GitHub ecosystem.
- **Automation:** GitHub Projects support automation through GitHub Actions, which can automate repetitive tasks like adding new issues to a project board.

**Limitations:**
- **Complexity in Multi-Team Management:** Managing multiple teams can become complex, especially when trying to synchronize metadata across projects or maintain a unified view for all teams[1].
- **Scalability Concerns:** Using a single project for all teams might not be scalable for day-to-day operations at the team level, as each team may require its own views[1].

## Azure Boards

**Adequacies:**
- **Agile Methodologies Support:** Azure Boards support both Kanban and Scrum methodologies, providing tools like backlogs, sprints, and dashboards for flexible work tracking[4][6].
- **Integration with GitHub:** Azure Boards can be integrated with GitHub, allowing for seamless tracking of work items and code changes[2].
- **Scalability and Insights:** Offers powerful analytics tools and customizable dashboards to visualize work and track progress across multiple teams[4].

**Limitations:**
- **Additional Subscription Required:** Requires a separate Azure DevOps Services subscription, which might add cost and complexity for some users[2].
- **Learning Curve:** While feature-rich, Azure Boards can have a steep learning curve, especially for teams not familiar with Azure DevOps[4].

## GitLab Issues

**Adequacies:**
- **Issue Boards:** GitLab Issue Boards provide a flexible way to organize and visualize workflows using Kanban or Scrum methodologies. They allow for easy tracking of issues across different stages of development[7][8].
- **Hierarchical Structure:** Supports a hierarchical structure with epics, issues, and sub-issues, making it suitable for complex project management[3].
- **Iteration Cadences:** Allows for setting up iteration cadences, which can automate the creation of future iterations and simplify workflow management[3].

**Limitations:**
- **Limited Free Features:** Some advanced features, like iteration cadences, are available only in the Ultimate tier, which may require a paid subscription[3].
- **Complexity in Large Organizations:** While suitable for multi-team planning, managing dependencies across many teams can become complex without proper setup and organization[3].

## Conclusion

Each tool has its strengths and weaknesses. GitHub Projects are ideal for teams already invested in the GitHub ecosystem, while Azure Boards offer robust agile methodologies support but require an additional subscription. GitLab Issues provide a comprehensive project management solution with advanced features like iteration cadences, but some features are limited to paid tiers. Ultimately, the choice depends on the specific needs and workflow of the team or organization.

## Citations

### 1. About teams & Agile tools - Azure DevOps - Microsoft Learn

**URL:** https://learn.microsoft.com/en-us/azure/devops/organizations/settings/about-teams-and-settings?view=azure-devops

# About teams and Agile tools

- 2025-07-17

Feedback

**Azure DevOps Services | Azure DevOps Server | Azure DevOps Server 2022 | Azure DevOps Server 2020**

Learn how you can structure and use your teams and Agile tools to support your growing organization. When your team grows beyond its intended size—typically anywhere from 6 to 9 members—you might consider moving from a one team structure to a two-team structure. You can then set up a hierarchical team structure, which provides several advantages to managers for tracking progress across teams. For more information, see Add another team.

Note

For more information, see the following articles:

- Use backlogs to manage projects
- Configure and customize Azure Boards
- Create a project using the process of your choice
- Customize your work tracking experience
- Create and manage inherited processes

Depending on the size of your organization and your tracking needs, you can set up a team structure similar to the following image shown. Do so by defining teams and their associated area paths.

The following scenarios apply:

- Each feature team can be associated with a single feature area path—such as *Customer Profile*, *Shopping Cart*, *Email*—or several area paths.
- Each management team, which focuses on a set of features, can choose several area paths to monitor.
- Each feature team has its distinct backlog to plan, determine priority, and track work.
- Portfolio or product owners can create their vision, roadmap, and goals for each release, monitor progress across their portfolio of projects, and manage risks and dependencies. For more information, see Portfolio management.... ## About area paths, feature teams, and management teams

Area paths serve the following purposes in Azure Boards:

- **Filter work items:** Determine which work items appear on a team backlog or board.
- **Apply additional filtering:** Further refine the work items that appear on a backlog or board. For details, see Interactively filter backlogs, boards, queries, and plans.
- **Group related work:** Organize work that shares a relationship, such as belonging to the same product, feature, or other work-level grouping.
- **Restrict access:** Set permissions to restrict modification of work items based on area path. Permissions can be configured for security groups.

Teams make their selections as follows:

- **Feature teams:** Choose one or more area paths to specify which work items will appear on their backlogs and boards.
- **Management teams:** Typically select all area paths that their feature teams work on. They might focus on Features and Epics, while feature teams concentrate on product backlog items such as User Stories (Agile), Product Backlog Items (Scrum), and Requirements (CMMI).

Note

Teams can be assigned a maximum of 300 **Area Paths**. For more information, see Work tracking, process, and project limits.

For more information, see Define area paths and assign to a team.... ## The default team

Each new project is configured with a default team named after the project. For example, the *Fabrikam* project is automatically configured with the *Fabrikam* team.

Backlogs, boards, and dashboards are set up for this default team, allowing you to start defining work items and your backlog immediately.

You can rename the default team and assign a different team as the default if needed.

## Each team gets their own set of tools

Each team you create gains access to a suite of Agile tools and team assets. These tools enable teams to work autonomously while collaborating with other teams across the enterprise. Each team can configure and customize these tools to support their unique workflows and processes.

Note

In addition to team dashboards, you can add a project dashboard, which isn't specific to any one team. For more information, see Add, rename, and delete dashboards.

These tools automatically filter the set of work items they display by referencing the following items:

- Default area path
- Iteration path
- Selected sprints

For more information about each tool and its configuration settings, see the following articles.

**Area**

**Tool**

**Team configuration tasks**

Backlogs

- Product backlog
- Features backlog
- Epics backlog
- Forecast

- Configure area paths
- Select active iteration paths (sprints)
- Select backlog levels
- Show bugs on backlogs & boards

Sprints and Scrum

- Sprint backlogs
- Sprint capacity
- Taskboard
- Sprint burndown

- Select active iteration paths (sprints)

Boards

- Kanban board
- Features board
- Epics board
- Cumulative flow

- Configure area paths
- Select default iteration path
- Select backlog levels
- Show bugs on backlogs & boards

Widgets

- New work item
- Sprint burndown
- Sprint capacity
- Sprint overview
- Team members

- Configure area paths
- Select active iteration paths (sprints)
- Add team members

Other tools

- Favorites
- Work item templates
- Delivery plans
- Queries
- Velocity
- Dashboards
- Alerts

Not applicable

Many of these tools are built from system queries that reference the team's area path. For example, a team's default area path filters the work items that appear on the team's backlog. Work items created using an Agile tool automatically assign areas and iterations based on team defaults.... ## Team defaults referenced by backlogs and boards

Work items that appear on team backlogs and boards are determined by the team's **Area Paths** and **Iteration Paths**. When you add work items to a backlog or board, team defaults are used to assign field values.

When you define a team, you specify the following:

- Selected Area Path(s)
- Default Area Path
- Selected Iteration Path(s)
- Backlog Iteration Path
- Default Iteration Path

All Agile tools reference the Area Path(s) defined for a team. The set of work items that appear on a backlog or board depends on the current **State** of a work item or its parent-child status.

Several tools also reference the team's default and selected Iteration Path or sprints. When you add a new work item from a team's backlog or board, the system assigns the team's **Default Area Path** and **Default Iteration Path** to it.

Note

New work items added through the **Work Items** page or the **New Work Items** widget on a team dashboard don't reference the **Default Iteration Path** assigned to the team. Instead, new work items are assigned the last **Iteration Path** selected by the user. New work items added through a team's **Sprints** backlog or taskboard are always assigned the **Iteration Path** associated with the selected sprint backlog or taskboard.... ## Structure hierarchical teams or scale agility within an enterprise

Although there's no concept of subteams, you can create teams whose area paths are under another team, which effectively creates a hierarchy of teams. For more information, see Add another team.

Also, the following articles walk you through the steps for configuring teams, area paths, and iterations to support portfolio management or enterprise organizations:

- Portfolio management
- Implement Scaled Agile Framework to support epics, release trains, and multiple backlogs

## Team groups

When you add a team, a security group is automatically created with the team name. You can use this group to filter queries. The name of team groups follows the pattern **[Project Name]\Team Name**. For example, the following query finds work assigned to members of the **[Fabrikam Fiber]\Email** team group.

You can also use the **@mention** control within discussions and pull requests to notify all members of a team. Start entering the name of a team or a security group, select the search icon, and then select from the options listed. For more information, see Use @mentions to further discussion.

## Work on more than one team

Can a user account belong to more than one team?

Yes. You can add user accounts as members of the project or to one or more teams added to the project. If you work on two or more Scrum teams, make sure you specify your sprint capacity for each team you work on.... ## Team member permissions

By default, team members inherit the permissions afforded to members of the project Contributors group. Members of this group can add and modify source code, create and delete test runs, and create and modify work items. Team members can collaborate on a Git project or check in work to the team's code base.

For more information about limiting access, see Set permissions and access for work tracking.

## Summary
- Each team owns its own backlog. To create a new backlog, create a new team.
- Each backlog has a corresponding board to track progress and update status.
- The team's specified area and iteration paths determine which work items appear on the backlog and board. You can easily decide to include or exclude work items under a specific area path.
- Each team can control how bugs show up on their backlogs and boards.
- For an overview of all team assets and how to configure them, see Manage teams and configure team tools.
- To have work done by several teams roll up into a portfolio backlog, set up the team hierarchy.
- To add fields or work item types, see Customize your work tracking experience.

## Related content
- Add another team
- Configure team settings
- Work across projects

## Feedback

Was this page helpful?

Yes
No

No

Need help with this topic?

Want to try using Ask Learn to clarify or guide you through this topic?

Ask Learn
Ask Learn

Suggest a fix?

Was this page helpful?

Need help with this topic?

Want to try using Ask Learn to clarify or guide you through this topic?

Ask Learn
Ask Learn

Suggest a fix?

## Additional resources

### 2. Best Practices for Managing Multiple Teams with GitHub Issues and ...

**URL:** https://github.com/orgs/community/discussions/137358

# Best Practices for Managing Multiple Teams with GitHub Issues and Projects (V2) #137358

Best Practices for Managing Multiple Teams with GitHub Issues and Projects (V2) #137358

anders-jagard

Aug 31, 2024 · 1 comment

Return to top

- -... ## anders-jagard Aug 31, 2024

-

### Select Topic Area

Question

### Feature Area

Projects

### Body

**Hi GitHub Community,**

I'm seeking advice on best practices for **managing GitHub Issues and Projects (V2) across multiple teams in my organization.** Here's the situation:

- **Team Structure:** Each team in our company has its own repositories and manages its own team backlog.
- **Feature Backlog & Roadmap:** I need to maintain a high-level feature backlog and roadmap that spans across these teams. For a single team, managing this is straightforward, but coordinating across multiple teams has proven to be a bit tricky.

### What I’ve Tried So Far:
1. **Separate Projects for Each Team:** Each team has its own GitHub Project, and I created a separate overarching project for tracking features across all repositories. Initially, this seemed like a good approach because:

   - I added a "Team" field to issues and could slice by team or repository when discussing cross-team priorities.
   - It allowed for some level of granularity in managing issues.

   **Challenges Encountered with this setup:**

   - Not all metadata (project custom fields such as estimate, size etc.) gets copied correctly between projects.
   - During this trial there were reports from developers about issues with board-status transitions not being recorded to the issues, which led to missed/lack of history.
   - This setup started feeling overly complex and potentially unmanageable. I know we could script all updates but I do want to keep it as clean as possible.
2. **One Unified Project for All Teams:** I'm also considering having a single project that all teams use, filtering views by repository or similar. However, this approach raises concerns about scalability and effectiveness for day-to-day operations at the team level. Each team would like their own views I would think...

### My Question to the Community:
- **What am I missing?** Are there simpler solutions or best practices that would help us manage issues, plan, and prioritize features across multiple teams more effectively?
- **How do you handle** cross-team feature tracking and roadmap management in a way that doesn’t become overly complex or prone to errors?

I'm looking for any advice or experiences you can share that might help us streamline our workflow without creating a monster of a project!

Thanks in advance for your insights.

### Guidelines
- I have read the above statement and can confirm my post is relevant to the GitHub feature areas Issues and/or Projects.... ## Replies: 1 comment

- -

### github-actions[bot] bot Oct 31, 2024

-

🕒 **Discussion Activity Reminder** 🕒

This Discussion has been labeled as dormant by an automated system for having no activity in the last 60 days. Please consider one the following actions:

1️⃣ Close as Out of Date: If the topic is no longer relevant, close the Discussion as
```
out of date
```
at the bottom of the page.

2️⃣ Provide More Information: Share additional details or context — or let the community know if you've found a solution on your own.

3️⃣ Mark a Reply as Answer: If your question has been answered by a reply, mark the most helpful reply as the solution.

Note: This dormant notification will only apply to Discussions with the
```
Question
```
label. To learn more, see our recent announcement.

Thank you for helping bring this Discussion to a resolution! 💬

0 replies

Category

Projects and Issues

Labels

Projects Question inactive

1 participant

### 3. Best Practices for Managing Multiple Teams with GitHub Issues and ...

**URL:** https://github.com/orgs/community/discussions/137358

# Best Practices for Managing Multiple Teams with GitHub Issues and Projects (V2) #137358

Best Practices for Managing Multiple Teams with GitHub Issues and Projects (V2) #137358

anders-jagard

Aug 31, 2024 · 1 comment

Return to top

- -... ## anders-jagard Aug 31, 2024

-

### Select Topic Area

Question

### Feature Area

Projects

### Body

**Hi GitHub Community,**

I'm seeking advice on best practices for **managing GitHub Issues and Projects (V2) across multiple teams in my organization.** Here's the situation:

- **Team Structure:** Each team in our company has its own repositories and manages its own team backlog.
- **Feature Backlog & Roadmap:** I need to maintain a high-level feature backlog and roadmap that spans across these teams. For a single team, managing this is straightforward, but coordinating across multiple teams has proven to be a bit tricky.

### What I’ve Tried So Far:
1. **Separate Projects for Each Team:** Each team has its own GitHub Project, and I created a separate overarching project for tracking features across all repositories. Initially, this seemed like a good approach because:

   - I added a "Team" field to issues and could slice by team or repository when discussing cross-team priorities.
   - It allowed for some level of granularity in managing issues.

   **Challenges Encountered with this setup:**

   - Not all metadata (project custom fields such as estimate, size etc.) gets copied correctly between projects.
   - During this trial there were reports from developers about issues with board-status transitions not being recorded to the issues, which led to missed/lack of history.
   - This setup started feeling overly complex and potentially unmanageable. I know we could script all updates but I do want to keep it as clean as possible.
2. **One Unified Project for All Teams:** I'm also considering having a single project that all teams use, filtering views by repository or similar. However, this approach raises concerns about scalability and effectiveness for day-to-day operations at the team level. Each team would like their own views I would think...

### My Question to the Community:
- **What am I missing?** Are there simpler solutions or best practices that would help us manage issues, plan, and prioritize features across multiple teams more effectively?
- **How do you handle** cross-team feature tracking and roadmap management in a way that doesn’t become overly complex or prone to errors?

I'm looking for any advice or experiences you can share that might help us streamline our workflow without creating a monster of a project!

Thanks in advance for your insights.

### Guidelines
- I have read the above statement and can confirm my post is relevant to the GitHub feature areas Issues and/or Projects.... ## Replies: 1 comment

- -

### github-actions[bot] bot Oct 31, 2024

-

🕒 **Discussion Activity Reminder** 🕒

This Discussion has been labeled as dormant by an automated system for having no activity in the last 60 days. Please consider one the following actions:

1️⃣ Close as Out of Date: If the topic is no longer relevant, close the Discussion as
```
out of date
```
at the bottom of the page.

2️⃣ Provide More Information: Share additional details or context — or let the community know if you've found a solution on your own.

3️⃣ Mark a Reply as Answer: If your question has been answered by a reply, mark the most helpful reply as the solution.

Note: This dormant notification will only apply to Discussions with the
```
Question
```
label. To learn more, see our recent announcement.

Thank you for helping bring this Discussion to a resolution! 💬

0 replies

Category

Projects and Issues

Labels

Projects Question inactive

1 participant

### 4. Best practices for Agile project management - Azure Boards

**URL:** https://learn.microsoft.com/en-us/azure/devops/boards/best-practices-agile-project-management?view=azure-devops

# Best practices for Agile project management

- 2025-09-30

Feedback

**Azure DevOps Services | Azure DevOps Server | Azure DevOps Server 2022 | Azure DevOps Server 2020**

This guide helps project managers get started with Azure Boards. It summarizes practical recommendations for configuring teams, planning work, and using Boards, Backlogs, Sprints, and Delivery Plans to deliver value predictably.

Note

If your team follows Kanban or Scrum specifically, see About Boards and Kanban or the Scrum tutorials.

Most recommendations apply to both Azure DevOps Services (cloud) and Azure DevOps Server (on-premises). Some features—such as Rollup, Analytics, and some portfolio planning tools—are available only in the cloud.

## Configure teams

Define a team for each delivery group that should work autonomously. Configure teams along value streams so each team can plan, track, and deliver independently while still rolling up to product-level plans.

Recommendations:

- Create a team per feature or delivery group (commonly 6–12 developers).
- Give each team its own area path and iteration cadence.
- Use team settings to assign default Area and Iteration paths so work items added by the team inherit correct context.

More information:

- Configure a hierarchy of teams
- Create or add a team... ## Configure sprints

Define iteration paths (sprints) at the project level, then assign teams to appropriate iterations. Keep a consistent sprint cadence across related teams where it helps coordination.

Recommendations:

- Choose a common cadence for teams that deliver together (1–4 weeks typical).
- Create at least six iterations to support planning for the next 3–6 months.
- Use iterations consistently for forecasting and sprint planning.

More information:

- Define and assign iteration paths
- Configure team iterations and sprints

## Choose work item types

Pick the work item types that match how your teams plan and deliver work. Map project-level work (Features, Epics) to team-level work (User Stories, Issues, PBIs) and let teams break work into Tasks.

Recommendations:

- Use Feature to represent customer-facing deliverables.
- Use User Story / Issue / Product Backlog Item for team-scoped work depending on your process.
- Use Task for developer work that fits within a sprint.
- Agree how teams handle Bugs (as backlog items or as development work).

More information:

- About work items
- Agile workflow in Azure Boards
- Default and work item fields used in process templates
- Define features and epics

## Create and maintain your product plan

Use the Features backlog as your product plan. Have project managers prioritize and refine features; let development teams decompose features into requirements and tasks.

Recommendations:

- Keep the Features backlog in priority order.
- Break features into sized requirements that teams can complete within sprints.
- Review and refine backlogs regularly (backlog grooming / refinement).

### Features backlog

Project managers create and prioritize features in the Features backlog. Each feature should represent a shippable capability.

### Product backlog

Teams add User Stories (or equivalent) to the product backlog, size them for a sprint, and map them to parent Features.

Recommendations:

- Size stories so a team can finish them in a single sprint.
- Keep acceptance criteria and the definition of done clear.
- Map unparented work to the appropriate Feature.

More information:

- Create your backlog
- Organize your backlog
- Forecast your backlog... ## Forecasting and milestone planning

Use the Forecast tool and team velocity to estimate when features might ship. Forecast requires estimates (Story Points, Effort, or Size) on requirements. If you prefer simple forecasting by count, assign estimate = 1 for each requirement.

Recommendations:

- Establish a consistent estimation approach across teams that feed a common product plan.
- Use Forecast to model several sprints ahead and validate assumptions.

## Manage dependencies

Track cross-team dependencies using Predecessor/Successor links and by surfacing dependencies in Delivery Plans.

Recommendations:

- Tag dependent work with a consistent tag (for example,
  ```
  dependency
  ```
  ) for quick queries.
- Use Predecessor/Successor link types to capture formal dependencies.
- Visualize dependencies in Delivery Plans or use query-based reports to triage blocking items.

More information:

- Track dependencies by using delivery plans
- Link work items

Note

Marketplace extensions (for example, Work Item Visualization) can help visualize relationships but aren't product-supported features by the Azure Boards product team.

## Work in sprints

Use the sprint backlog and Taskboard to plan and deliver sprint work. Update statuses daily so burndown and progress charts remain accurate.

Recommendations:

- Plan each sprint with the team and define a sprint goal.
- Ensure work items assigned to the sprint have clear scope and acceptance criteria.
- Update remaining work and status throughout the sprint.
- Monitor the Sprint burndown chart to spot scope creep or blockers.

More information:

- Assign backlog items to a sprint
- Configure and monitor sprint burndown... ## Review progress and delivery

Use the Features board, rollup columns on the Features backlog, and Delivery Plans to review progress across teams.

Recommendations:

- Add rollup progress or totals to the Features backlog to monitor completion at a glance.
- Customize Features board columns to match your delivery lifecycle (for example: Research, On Deck, In Progress, Customer Rollout).
- Use Delivery Plans to coordinate cross-team dates and dependencies.

More information:

- Display rollup progress or totals
- Review team delivery plans

## Process improvement

Make continuous improvement part of your cadence. Use retrospectives, velocity charts, and dashboards to identify improvements and track progress.

Recommendations:

- Hold regular retrospectives and capture improvement actions.
- Use velocity and completed work metrics to validate estimation approaches.
- Track improvement work on a dedicated board or backlog.

More information:

- View and configure team velocity
- Add and manage dashboards

## Next step

Configure and customize Azure Boards

## Related content
- Manage requirements
- Work with multi-team ownership of backlog items
- Why use Azure Boards to plan and track your work

## Feedback

Was this page helpful?

Yes
No

No

Need help with this topic?

Want to try using Ask Learn to clarify or guide you through this topic?

Ask Learn
Ask Learn

Suggest a fix?

Was this page helpful?

Need help with this topic?

Want to try using Ask Learn to clarify or guide you through this topic?

Ask Learn
Ask Learn

Suggest a fix?

### 5. About teams & Agile tools - Azure DevOps - Microsoft Learn

**URL:** https://learn.microsoft.com/en-us/azure/devops/organizations/settings/about-teams-and-settings?view=azure-devops

# About teams and Agile tools

- 2025-07-17

Feedback

**Azure DevOps Services | Azure DevOps Server | Azure DevOps Server 2022 | Azure DevOps Server 2020**

Learn how you can structure and use your teams and Agile tools to support your growing organization. When your team grows beyond its intended size—typically anywhere from 6 to 9 members—you might consider moving from a one team structure to a two-team structure. You can then set up a hierarchical team structure, which provides several advantages to managers for tracking progress across teams. For more information, see Add another team.

Note

For more information, see the following articles:

- Use backlogs to manage projects
- Configure and customize Azure Boards
- Create a project using the process of your choice
- Customize your work tracking experience
- Create and manage inherited processes

Depending on the size of your organization and your tracking needs, you can set up a team structure similar to the following image shown. Do so by defining teams and their associated area paths.

The following scenarios apply:

- Each feature team can be associated with a single feature area path—such as *Customer Profile*, *Shopping Cart*, *Email*—or several area paths.
- Each management team, which focuses on a set of features, can choose several area paths to monitor.
- Each feature team has its distinct backlog to plan, determine priority, and track work.
- Portfolio or product owners can create their vision, roadmap, and goals for each release, monitor progress across their portfolio of projects, and manage risks and dependencies. For more information, see Portfolio management.... ## About area paths, feature teams, and management teams

Area paths serve the following purposes in Azure Boards:

- **Filter work items:** Determine which work items appear on a team backlog or board.
- **Apply additional filtering:** Further refine the work items that appear on a backlog or board. For details, see Interactively filter backlogs, boards, queries, and plans.
- **Group related work:** Organize work that shares a relationship, such as belonging to the same product, feature, or other work-level grouping.
- **Restrict access:** Set permissions to restrict modification of work items based on area path. Permissions can be configured for security groups.

Teams make their selections as follows:

- **Feature teams:** Choose one or more area paths to specify which work items will appear on their backlogs and boards.
- **Management teams:** Typically select all area paths that their feature teams work on. They might focus on Features and Epics, while feature teams concentrate on product backlog items such as User Stories (Agile), Product Backlog Items (Scrum), and Requirements (CMMI).

Note

Teams can be assigned a maximum of 300 **Area Paths**. For more information, see Work tracking, process, and project limits.

For more information, see Define area paths and assign to a team.... ## The default team

Each new project is configured with a default team named after the project. For example, the *Fabrikam* project is automatically configured with the *Fabrikam* team.

Backlogs, boards, and dashboards are set up for this default team, allowing you to start defining work items and your backlog immediately.

You can rename the default team and assign a different team as the default if needed.

## Each team gets their own set of tools

Each team you create gains access to a suite of Agile tools and team assets. These tools enable teams to work autonomously while collaborating with other teams across the enterprise. Each team can configure and customize these tools to support their unique workflows and processes.

Note

In addition to team dashboards, you can add a project dashboard, which isn't specific to any one team. For more information, see Add, rename, and delete dashboards.

These tools automatically filter the set of work items they display by referencing the following items:

- Default area path
- Iteration path
- Selected sprints

For more information about each tool and its configuration settings, see the following articles.

**Area**

**Tool**

**Team configuration tasks**

Backlogs

- Product backlog
- Features backlog
- Epics backlog
- Forecast

- Configure area paths
- Select active iteration paths (sprints)
- Select backlog levels
- Show bugs on backlogs & boards

Sprints and Scrum

- Sprint backlogs
- Sprint capacity
- Taskboard
- Sprint burndown

- Select active iteration paths (sprints)

Boards

- Kanban board
- Features board
- Epics board
- Cumulative flow

- Configure area paths
- Select default iteration path
- Select backlog levels
- Show bugs on backlogs & boards

Widgets

- New work item
- Sprint burndown
- Sprint capacity
- Sprint overview
- Team members

- Configure area paths
- Select active iteration paths (sprints)
- Add team members

Other tools

- Favorites
- Work item templates
- Delivery plans
- Queries
- Velocity
- Dashboards
- Alerts

Not applicable

Many of these tools are built from system queries that reference the team's area path. For example, a team's default area path filters the work items that appear on the team's backlog. Work items created using an Agile tool automatically assign areas and iterations based on team defaults.... ## Team defaults referenced by backlogs and boards

Work items that appear on team backlogs and boards are determined by the team's **Area Paths** and **Iteration Paths**. When you add work items to a backlog or board, team defaults are used to assign field values.

When you define a team, you specify the following:

- Selected Area Path(s)
- Default Area Path
- Selected Iteration Path(s)
- Backlog Iteration Path
- Default Iteration Path

All Agile tools reference the Area Path(s) defined for a team. The set of work items that appear on a backlog or board depends on the current **State** of a work item or its parent-child status.

Several tools also reference the team's default and selected Iteration Path or sprints. When you add a new work item from a team's backlog or board, the system assigns the team's **Default Area Path** and **Default Iteration Path** to it.

Note

New work items added through the **Work Items** page or the **New Work Items** widget on a team dashboard don't reference the **Default Iteration Path** assigned to the team. Instead, new work items are assigned the last **Iteration Path** selected by the user. New work items added through a team's **Sprints** backlog or taskboard are always assigned the **Iteration Path** associated with the selected sprint backlog or taskboard.... ## Structure hierarchical teams or scale agility within an enterprise

Although there's no concept of subteams, you can create teams whose area paths are under another team, which effectively creates a hierarchy of teams. For more information, see Add another team.

Also, the following articles walk you through the steps for configuring teams, area paths, and iterations to support portfolio management or enterprise organizations:

- Portfolio management
- Implement Scaled Agile Framework to support epics, release trains, and multiple backlogs

## Team groups

When you add a team, a security group is automatically created with the team name. You can use this group to filter queries. The name of team groups follows the pattern **[Project Name]\Team Name**. For example, the following query finds work assigned to members of the **[Fabrikam Fiber]\Email** team group.

You can also use the **@mention** control within discussions and pull requests to notify all members of a team. Start entering the name of a team or a security group, select the search icon, and then select from the options listed. For more information, see Use @mentions to further discussion.

## Work on more than one team

Can a user account belong to more than one team?

Yes. You can add user accounts as members of the project or to one or more teams added to the project. If you work on two or more Scrum teams, make sure you specify your sprint capacity for each team you work on.... ## Team member permissions

By default, team members inherit the permissions afforded to members of the project Contributors group. Members of this group can add and modify source code, create and delete test runs, and create and modify work items. Team members can collaborate on a Git project or check in work to the team's code base.

For more information about limiting access, see Set permissions and access for work tracking.

## Summary
- Each team owns its own backlog. To create a new backlog, create a new team.
- Each backlog has a corresponding board to track progress and update status.
- The team's specified area and iteration paths determine which work items appear on the backlog and board. You can easily decide to include or exclude work items under a specific area path.
- Each team can control how bugs show up on their backlogs and boards.
- For an overview of all team assets and how to configure them, see Manage teams and configure team tools.
- To have work done by several teams roll up into a portfolio backlog, set up the team hierarchy.
- To add fields or work item types, see Customize your work tracking experience.

## Related content
- Add another team
- Configure team settings
- Work across projects

## Feedback

Was this page helpful?

Yes
No

No

Need help with this topic?

Want to try using Ask Learn to clarify or guide you through this topic?

Ask Learn
Ask Learn

Suggest a fix?

Was this page helpful?

Need help with this topic?

Want to try using Ask Learn to clarify or guide you through this topic?

Ask Learn
Ask Learn

Suggest a fix?

## Additional resources

## Metadata

```json
{
  "planId": "plan_69",
  "executionTime": 43917,
  "replanned": false
}
```

## Reasoning Insights

- Query complexity: high (1.90)
- Using advanced heuristic analysis

**Confidence:** 75.0%

## Planning Log

```
🎯 GOAP Planning & Execution Log
================================
🧠 Strange Loop Reasoning:
  • Query complexity: high (1.90)
  • Using advanced heuristic analysis
  • Confidence: 75.0%

📋 Plan Execution Summary:
  • Steps executed: 4
  • Success: Yes
  • Replanned: No
```

# Search Results

**Query:** Azure DevOps Boards features sprint planning backlog management Kanban Scrum dashboards queries customization 2024 2025
**Date:** 2025-10-27T14:37:06.024Z

## Answer

Azure DevOps Boards is a powerful tool within the Azure DevOps suite, designed to support agile project management methodologies such as Scrum and Kanban. It offers a range of features that facilitate sprint planning, backlog management, and customization to fit various workflows. Here's a detailed overview of its key features and functionalities:

## Features of Azure DevOps Boards

### 1. **Agile Templates and Customization**
Azure Boards provides four out-of-the-box process templates: Basic, Agile, Scrum, and CMMI. These templates come with predefined work item types and states, allowing teams to start quickly and customize as needed[1][3]. Teams can create inherited processes to add custom work item types or states, tailoring the workflow to their specific needs[1][3].

### 2. **Sprint Planning and Backlog Management**
- **Sprint Planning:** Azure Boards supports Scrum practices by allowing teams to plan and manage sprints. This includes defining sprint goals, allocating resources, and tracking progress using burndown charts[1]. Teams can assign work items to sprints by dragging them from the product backlog to the sprint backlog.
- **Backlog Management:** Teams can prioritize and organize work items in product backlogs. This helps in planning upcoming work and aligning it with business objectives[1][6]. Backlogs can be refined regularly to ensure they remain relevant and focused on high-priority items[3].

### 3. **Kanban Boards**
- **Visualization and Flow Management:** Kanban boards in Azure DevOps provide a visual representation of the workflow, allowing teams to track work items as they move through different stages[5][9]. Teams can customize columns to match their workflow stages and set Work-in-Progress (WIP) limits to prevent bottlenecks[5][9].
- **Swimlanes and Custom Columns:** Boards can be further customized with swimlanes for categorizing work (e.g., features vs. tech debt) and custom columns for additional stages (e.g., code review)[1][8].

### 4. **Dashboards and Queries**
- **Dashboards:** Teams can create custom dashboards to track progress and metrics such as active bugs, backlog by priority, or sprint burndown charts[2][7]. These dashboards can be shared across teams for transparency.
- **Queries:** Azure Boards allows teams to build filtered lists of work items using queries. These can be used for bulk updates, triage, or creating trend charts for dashboards[2][7].

### 5. **Traceability and Integration**
Azure Boards provides end-to-end traceability by linking work items to code changes, builds, and releases. This integration helps in tracking the lineage of work from requirement to deployment[1][2]. It also supports integration with other tools like GitHub for linking commits and pull requests to work items[2].

## Best Practices for Using Azure DevOps Boards

### 1. **Define Clear Work Items and Hierarchy**
Use descriptive titles and acceptance criteria for work items. Organize work items into a hierarchy (Epics → Features → User Stories → Tasks) to maintain traceability from strategy to execution[3].

### 2. **Groom and Prioritize the Backlog**
Regularly review and prioritize the backlog to ensure it aligns with business objectives. Remove outdated items to avoid clutter[3].

### 3. **Plan Realistically and Limit WIP**
For Scrum, use velocity and capacity tools to plan realistic sprints. For Kanban, set WIP limits to prevent multitasking and track progress with burndown charts or Cumulative Flow Diagrams (CFDs)[3][9].

### 4. **Customize Boards to Match Your Workflow**
Tailor boards by adding or renaming columns to reflect your team's workflow stages. Use swimlanes for special cases like urgent bugs[3][8].

By leveraging these features and best practices, teams can effectively manage their agile projects, enhance collaboration, and improve productivity using Azure DevOps Boards.

## Citations

### 1. Implement Scrum practices for your team in Azure Boards

**URL:** https://learn.microsoft.com/en-us/azure/devops/boards/sprints/scrum-overview?view=azure-devops

# Implement Scrum practices for your team in Azure Boards

- 2024-11-04

Feedback

**Azure DevOps Services | Azure DevOps Server 2022 | Azure DevOps Server 2020**

Your Sprints tools include a filtered backlog based on an Iteration Path and a similarly filtered taskboard. These tools are useful for implementing Scrum practices. With Scrum, you can schedule and plan sprints, update your taskboard, and monitor your sprint burndown.

Scrum methods use Iteration Paths, also referred to as sprints, to plan work to for a team within a specific time period and cadence. To get started, several sprints are predefined for your team. If you're new to Scrum, get an overview from What is Scrum?.

Note

If you don't see the desired work items on your backlog or board, see Create and manage your backlog. For more information, see What is Azure Boards?

## Use Azure Boards to implement Scrum

The general sequence of steps for implementing Scrum using Azure Boards is as follows:

### 1. Configure teams and sprints
1. Define project-level Iteration Paths and set dates
2. (Optional) Add project-level Area Paths (Or, add an area path when you configure each team)
3. Add teams
4. Select team-level Iteration Paths.

### 2. Create team backlog
1. Create and organize your team backlog.
2. (Optional) Forecast your team backlog.

### 3. Implement a sprint

Quickly assign work items to a sprint by dragging and dropping them from the product backlog to the sprint.

1. Assign backlog items to a sprint
2. Add tasks to backlog items
3. Set sprint capacity
4. Adjust work to fit sprint capacity
5. (Optional) Share your sprint plan
6. Update the Taskboard
7. Monitor your sprint burndown... ## Close out a sprint
1. End of sprint activities
2. Sprint retrospective meetings

## Sprint backlogs and Taskboards overview

Sprint backlogs and Taskboards provide a filtered view of work items a team assigned to a specific iteration path, or sprint. Sprints are defined for a project and then selected by teams. From your backlog, you can map work to an iteration path using drag-and-drop, and then view that work in a separate **sprint backlog**.

## How selected sprints show up on the backlog

Each sprint that you select for your team provides access to a sprint backlog, taskboard, and other Agile tools for planning and tracking work.

1. Gain an overview of your sprint planning by turning on the **Planning** view option. From the product backlog or any sprint backlog, choose the view options icon and select **Planning**.

   Note

   The Planning pane only shows the current sprint and the next 10 future sprints in the list, even if more have been selected for the team.

   The set of sprints selected for your team appears. If you don't see any sprints listed, you can add sprints or select existing sprints for your team's use. To learn how, see Define sprints.
2. To select a sprint backlog, you can choose one of the sprint links from the **Planning** pane, or from a Sprint backlog, choose a sprint from the sprint selector.... ## Track team capacity

Once you define iteration (sprint) paths and configure team iterations, you can start using the following tools to plan your sprint.

At the start of each sprint, plan the work that your team can commit to. The three Agile tools that support this work include the sprint backlog, capacity planning, and capacity bars. The sprint backlog contains a filtered subset of backlog items whose iteration path corresponds to the current sprint.

### Team capacity planning tool

By setting team capacity, the team knows exactly the total number of work hours or days the team has for each sprint. With this tool, you set individual team member capacity and days off. And, conveniently, you can set holidays or shared days off taken by the entire team.

Setting capacity for each team member working during a sprint causes the capacity bar for that individual to appear.

For more information, see Set capacity for the team and team members.

### Individual and team capacity bars

With capacity bars, you can quickly see who is over, at, or under capacity. Capacity bars update with each of these activities:

- Tasks are assigned with nonzero remaining work
- Change in remaining work
- Date change within the sprint cycle. Individual and team capacity always reflects their capacity from the current day until the end of the sprint.

Here's how to interpret the capacity colors:... ## Update tasks and monitor burndown

During a sprint, use the taskboard and sprint burndown chart to track their progress. Your sprint burndown chart provides you with an at-a-glance visual to determine if your team is on track to meet their sprint plan.

**Taskboard** Your Taskboard provides an interactive progress board for work required to complete the sprint backlog. During your sprint, update the status of tasks and the remaining work for each task.

Updating tasks daily or several times a week yields a smoother burndown chart.

**Sprint burndown chart**

Use the sprint burndown chart to mitigate risk and check for scope creep throughout your sprint cycle. The burndown chart reflects the progress made by your team in completing all the work they estimated during their sprint planning meeting.

The ideal trend line always indicates a steady burndown. The blue area, however, represents what's actually going on. It shows the buildup of work as team members add tasks and the reduction of work as team members complete those tasks.... ## Use velocity and forecast tools to predict work effort

Use sprint planning and tracking tools for each sprint. Also, use the velocity and forecast tools to estimate work that can be completed in future sprints.

Velocity provides a useful metric for gaining insight into how much work your team can complete during a sprint cycle. And, the forecast tool provides a means for determining how much work your team can complete within a sprint. This amount is based on a specified team velocity.

After several sprints, use the Velocity chart and Forecast tool tool to estimate work that can be accomplished in future sprints.

**Velocity chart** Each team is associated with one and only one velocity chart. The green bar within the chart indicates the total estimated effort (story points or size) of backlog items (user stories or requirements) completed within the sprint. (Blue corresponds to the estimated effort of items not yet completed.) Velocity varies depending on team capacity, sprint over sprint. However, over time, the velocity should indicate a reliable average that can be used to forecast the full backlog. By minimizing the variability of backlog item size—effort or story points—you gain more reliable velocity metrics.

**Forecast tool** Use the forecast tool to get an idea of how many and which items you can complete within a sprint. By plugging in a velocity, you can see which items are within scope for the set of sprints the team selected. As shown here, a velocity of 15 indicates that it takes three sprints to complete the work shown.*... ## Query sprint scope changes

There isn't a sprint scope change chart or widget. But, you can query for work items added to a sprint or moved out of a sprint after the start of the sprint. Use the steps provided next.

## List work items added after the start of the sprint
1. Open the velocity chart for the team and choose the **Planned** bar for the sprint of interest. Use the Planned bar for a velocity chart widget or the team backlog velocity chart.
2. The Query Results page opens with a list of work items defined for the sprint at the start of the sprint, the first day of the sprint. This list is an itemized list of work item IDs.
3. Choose the **Editor** page to edit the query.
4. List the items that were added to the sprint after the sprint's start. To do so, change the query to add and change the following clauses:

   - Add a clause at the top to specify the Work Item Types of interest
   - Change the Operator for the ID Field to Not In.
   - Add the Iteration Path for the sprint of interest.
   - Add the Area Path for the team.

   The updated query should look similar to the following image.
5. Add **Created Date** as a column option, and sort by that field. View the existing work items that were added to the sprint and what newly created work items were added.

For more information, see Query fields, operators, and macros in Azure Boards.... ## List work items moved out of the sprint
1. Open the velocity chart for the team and choose the **Planned** bar for the sprint of interest. Use the Planned bar for a velocity chart widget or the team backlog velocity chart.
2. The Query Results page opens with a work item list defined for the sprint at the sprint's start, the first day of the sprint. This list is an itemized list of work item IDs.
3. Choose the **Editor** page to edit the query.
4. List the items that were moved out of the sprint after the sprint's start. To do so, change the query to add and change the following clauses:

   - Add a clause at the top to specify the Work Item Types of interest.
   - Add the Iteration Path for the sprint of interest and specify **Not Under** operator.
   - Add the Area Path for the team.

   The updated query should look similar to the following image.

For other options to determine changes to the sprint scope, see Query by date or current iteration, List work items moved out of a sprint.

## Next step

Schedule sprints

### 2. Azure Boards Complete Guide [2025] – Features & Best ...

**URL:** https://www.codeant.ai/blogs/azure-boards

# Azure Boards Complete Guide [2025]

### Amartya Jha

Founder & CEO, CodeAnt AI

Azure DevOps Boards is an agile project management tool within Microsoft’s Azure DevOps suite. It helps teams plan, track, and collaborate across the entire software development lifecycle.

With Boards, you get customizable Kanban-style boards, sprint backlogs, and dashboards that make work visible, whether you’re tracking a small feature or coordinating across multiple teams in an enterprise portfolio.

In this beginner’s guide, we’ll cover:

What Azure Boards are and how they work

How to create and use them effectively

Key features and use cases (Kanban vs Scrum)

Advanced tips and best practices for teams

How Boards fit into the larger DevOps process (and even AI-assisted workflows)

By the end, you’ll see how Azure Boards can improve your team’s productivity and drive faster, higher-quality delivery, a priority for developers, project managers, and engineering leaders alike.

But, first

*Check out this * **Azure DevOps AI Code Reviews** * that cut code review time and bugs by 50%.*... ## What Are Azure DevOps Boards?

Azure Boards is one of the five core services in the Azure DevOps platform (alongside Repos, Pipelines, Test Plans, and Artifacts).

Figure 1: Azure Boards workflow lifecycle

It’s essentially a work tracking system that allows teams to:

Organize and manage work items (user stories, tasks, bugs, features, epics)

Visualize progress through boards, backlogs, and dashboards

Collaborate in real time with discussions, attachments, and links

Trace work items end-to-end, connecting requirements to commits, pull requests, builds, and test results

Figure 2: Azure Boards hubs UI

### Features and Use Cases

Azure Boards adapts to many scenarios, thanks to its flexibility:

**Agile templates out of the box:**Basic, Agile, Scrum, and CMMI, each with predefined work item types and states. **Configurable boards:**Drag-and-drop Kanban boards and sprint taskboards tailored to your workflow. **Rich backlog management:**Prioritize and plan upcoming work with product backlogs and sprint planning tools. **Dashboards and reporting:**Track progress with burndown charts, velocity charts, and custom dashboards. **Traceability:**Link tasks to features, bugs to user stories, and all of it back to code changes for complete transparency.

Common use cases include managing product backlogs, sprint planning, bug tracking, and portfolio-level coordination across multiple teams.... ## Kanban vs. Scrum Boards in Azure DevOps

Azure Boards supports both

**Kanban** and **Scrum** methodologies, two of the most widely used agile approaches.

**Kanban Boards (flow-based):**

Continuous work tracking without fixed timeboxes

Cards move across columns (e.g., To Do → In Progress → Done)

Supports WIP limits and Cumulative Flow Diagrams (CFDs)

Best for continuous delivery teams or those handling unpredictable inbound work

**Scrum Boards (time-boxed):**

Tied to fixed-length sprints (e.g., 2 weeks)

Sprint backlog → broken down into tasks → tracked on a Sprint Taskboard

Includes capacity planning, burndown charts, and velocity tracking

Best for teams that prefer structured iterations and forecasting

Figure 3: Comparison of Kanban vs Scrum boards in Azure DevOps.

**Tip:** The same underlying work items can be viewed in different ways, backlogs, Kanban boards, or sprint boards, so teams can mix approaches if needed. This flexibility makes Azure Boards useful for both startups iterating fast and large enterprises aligning multiple teams.

You can check out Azure DevOps AI Code Reviews that helps you cut code review time and bugs by 50%.

Related reads:

7 Best Azure DevOps Code Review Tools in 2025

Azure Devops Automated Code Review with CodeAnt AI

The Code Review Challenge on Azure DevOps... ## Advanced Features of Azure DevOps Boards

Once you’re comfortable with the basics, Azure Boards offers advanced features that can take your project tracking to the next level. These tools improve visibility, highlight priorities, strengthen traceability, and unlock deeper analytics.

### 1. Swimlanes and Custom Columns

Swimlanes let you split your Kanban board into horizontal “tracks” for different categories of work. By default, everything goes into a single lane, but you can add lanes such as:

Expedite lane → for urgent, business-critical items.

Work type lanes → Features vs Tech Debt.

Customer lanes → if you serve multiple clients.

You can even set rules to route new work items into a specific swimlane (e.g., all Priority = 1 items go into Expedite).

Columns are just as flexible:

Add new stages (e.g.,

*Code Review*between *In Progress*and *Done*).

Use split columns (Doing/Done) to show handoffs clearly.

Apply WIP (Work-in-Progress) limits to keep flow healthy and avoid overloading a stage.

*Together, columns + swimlanes give you two-dimensional visibility: vertical = workflow stages, horizontal = categories/urgency.*

### 2. Linking Work Items for Traceability

Azure Boards is more than sticky notes on a wall—it’s a full traceability system. You can:

**Build hierarchies:**Epics → Features → User Stories → Tasks. Progress rolls up naturally. **Mark relationships:**Predecessors/Successors, Duplicates, Related. **Link to code:**Add work item IDs in commits/PRs (e.g.,

`Fixes AB#123`) and Boards automatically tie them together.

**Integrate with pipelines:**Work items can show which build or release included them. **Connect testing:**Link requirements to test cases and bugs.

*For managers, this means answering big questions instantly:* *“Which PRs closed this feature?”* *“Is this user story deployed to production yet?”*

No more manual chasing across repos and spreadsheets.... ### 3. Analytics and Reporting

Azure Boards comes with built-in reporting, and you can go deeper with the Analytics service:

**Built-in widgets & charts:**

Sprint burndown

Velocity charts

Cumulative Flow Diagram (CFD)

Cycle/Lead Time trends

**Dashboards:**Create custom team dashboards with live metrics (e.g., active bugs, backlog by priority). **Power BI integration:**For advanced reporting, velocity over quarters, bug burndown, or even forecasting sprint capacity. **Queries:**Flexible filters (e.g., all bugs closed in the last 30 days tagged “security”) that can be charted or exported. **Delivery Plans view:**Calendar-style roadmap across teams, perfect for program managers.

Key agile metrics available in Azure Boards:

Velocity (Scrum teams)

Cycle time / Lead time (Kanban teams)

Throughput (items delivered per sprint or week)

Bonus: Combine Azure Boards data with AI-driven tools like CodeAnt.ai to extend insights into code quality, PR cycle time, and DORA metrics (deployment frequency, change failure rate). This gives engineering leaders a 360° view of delivery health.

*With these features, Azure Boards goes from a simple task tracker to a powerful DevOps command center, connecting people, process, and code.*

Once you’re familiar with swimlanes, traceability, and analytics, the next step is putting it all into practice with proven habits. That’s where best practices come in... ## Best Practices for Using Azure DevOps Boards 2025

Azure DevOps Boards is flexible, but to unlock its full potential you need discipline and the right practices. Below are proven Azure Boards best practices that help teams deliver faster, maintain quality, and stay aligned.

### 1. Define Clear Work Items and Hierarchy

Write descriptive titles and acceptance criteria so everyone knows what “done” means.

Use the hierarchy (Epics → Features → Stories/Tasks) to keep work traceable from strategy to execution.

Example: Group stories under features to show how day-to-day work contributes to bigger business goals.

### 2. Groom and Prioritize the Backlog

Keep your backlog ordered by value and revisit it often.

Remove or refine outdated work items to avoid clutter.

A clean backlog makes sprint planning or Kanban replenishment easier and keeps teams aligned with priorities.

### 3. Plan Realistically and Limit WIP

For Scrum: use velocity and capacity tools in Azure Boards to plan sprints you can actually finish.

For Kanban: set WIP limits on columns to prevent multitasking overload.

Track with burndown charts or CFDs and adjust early if things slip.

### 4. Customize Boards to Match Your Workflow

Add or rename columns (e.g., Design → Dev → Review → Deploy) to reflect reality.

Use swimlanes for special cases (like an

*Expedite lane*for urgent bugs).

Apply tags or rules (e.g., “TechDebt”, “Security”) so you can filter and track by work type.... ## Conclusion: Why Azure Boards Should Be Your Team’s Backbone

Azure DevOps Boards is more than a project management tool, it’s the backbone of modern software delivery. When paired with CI/CD, analytics, and AI-driven quality checks, it transforms how teams plan, build, and ship software.

If you’re serious about:

Accelerating delivery cycles without sacrificing quality

Building secure, compliant pipelines

Driving data-backed engineering decisions

Keeping dev, ops, and business fully aligned

…then Azure Boards should be at the core of your DevOps toolchain.

Ready to go beyond basic tracking? Try integrating Azure DevOps with CodeAnt AI to add automated code reviews, security scanning, and AI-powered quality gates directly into your pipelines.

With the right setup, every item you move to “Done” will truly mean done, tested, reviewed, and production-ready.

### 3. Implement Scrum practices for your team in Azure Boards

**URL:** https://learn.microsoft.com/en-us/azure/devops/boards/sprints/scrum-overview?view=azure-devops

# Implement Scrum practices for your team in Azure Boards

- 2024-11-04

Feedback

**Azure DevOps Services | Azure DevOps Server 2022 | Azure DevOps Server 2020**

Your Sprints tools include a filtered backlog based on an Iteration Path and a similarly filtered taskboard. These tools are useful for implementing Scrum practices. With Scrum, you can schedule and plan sprints, update your taskboard, and monitor your sprint burndown.

Scrum methods use Iteration Paths, also referred to as sprints, to plan work to for a team within a specific time period and cadence. To get started, several sprints are predefined for your team. If you're new to Scrum, get an overview from What is Scrum?.

Note

If you don't see the desired work items on your backlog or board, see Create and manage your backlog. For more information, see What is Azure Boards?

## Use Azure Boards to implement Scrum

The general sequence of steps for implementing Scrum using Azure Boards is as follows:

### 1. Configure teams and sprints
1. Define project-level Iteration Paths and set dates
2. (Optional) Add project-level Area Paths (Or, add an area path when you configure each team)
3. Add teams
4. Select team-level Iteration Paths.

### 2. Create team backlog
1. Create and organize your team backlog.
2. (Optional) Forecast your team backlog.

### 3. Implement a sprint

Quickly assign work items to a sprint by dragging and dropping them from the product backlog to the sprint.

1. Assign backlog items to a sprint
2. Add tasks to backlog items
3. Set sprint capacity
4. Adjust work to fit sprint capacity
5. (Optional) Share your sprint plan
6. Update the Taskboard
7. Monitor your sprint burndown... ## Close out a sprint
1. End of sprint activities
2. Sprint retrospective meetings

## Sprint backlogs and Taskboards overview

Sprint backlogs and Taskboards provide a filtered view of work items a team assigned to a specific iteration path, or sprint. Sprints are defined for a project and then selected by teams. From your backlog, you can map work to an iteration path using drag-and-drop, and then view that work in a separate **sprint backlog**.

## How selected sprints show up on the backlog

Each sprint that you select for your team provides access to a sprint backlog, taskboard, and other Agile tools for planning and tracking work.

1. Gain an overview of your sprint planning by turning on the **Planning** view option. From the product backlog or any sprint backlog, choose the view options icon and select **Planning**.

   Note

   The Planning pane only shows the current sprint and the next 10 future sprints in the list, even if more have been selected for the team.

   The set of sprints selected for your team appears. If you don't see any sprints listed, you can add sprints or select existing sprints for your team's use. To learn how, see Define sprints.
2. To select a sprint backlog, you can choose one of the sprint links from the **Planning** pane, or from a Sprint backlog, choose a sprint from the sprint selector.... ## Track team capacity

Once you define iteration (sprint) paths and configure team iterations, you can start using the following tools to plan your sprint.

At the start of each sprint, plan the work that your team can commit to. The three Agile tools that support this work include the sprint backlog, capacity planning, and capacity bars. The sprint backlog contains a filtered subset of backlog items whose iteration path corresponds to the current sprint.

### Team capacity planning tool

By setting team capacity, the team knows exactly the total number of work hours or days the team has for each sprint. With this tool, you set individual team member capacity and days off. And, conveniently, you can set holidays or shared days off taken by the entire team.

Setting capacity for each team member working during a sprint causes the capacity bar for that individual to appear.

For more information, see Set capacity for the team and team members.

### Individual and team capacity bars

With capacity bars, you can quickly see who is over, at, or under capacity. Capacity bars update with each of these activities:

- Tasks are assigned with nonzero remaining work
- Change in remaining work
- Date change within the sprint cycle. Individual and team capacity always reflects their capacity from the current day until the end of the sprint.

Here's how to interpret the capacity colors:... ## Update tasks and monitor burndown

During a sprint, use the taskboard and sprint burndown chart to track their progress. Your sprint burndown chart provides you with an at-a-glance visual to determine if your team is on track to meet their sprint plan.

**Taskboard** Your Taskboard provides an interactive progress board for work required to complete the sprint backlog. During your sprint, update the status of tasks and the remaining work for each task.

Updating tasks daily or several times a week yields a smoother burndown chart.

**Sprint burndown chart**

Use the sprint burndown chart to mitigate risk and check for scope creep throughout your sprint cycle. The burndown chart reflects the progress made by your team in completing all the work they estimated during their sprint planning meeting.

The ideal trend line always indicates a steady burndown. The blue area, however, represents what's actually going on. It shows the buildup of work as team members add tasks and the reduction of work as team members complete those tasks.... ## Use velocity and forecast tools to predict work effort

Use sprint planning and tracking tools for each sprint. Also, use the velocity and forecast tools to estimate work that can be completed in future sprints.

Velocity provides a useful metric for gaining insight into how much work your team can complete during a sprint cycle. And, the forecast tool provides a means for determining how much work your team can complete within a sprint. This amount is based on a specified team velocity.

After several sprints, use the Velocity chart and Forecast tool tool to estimate work that can be accomplished in future sprints.

**Velocity chart** Each team is associated with one and only one velocity chart. The green bar within the chart indicates the total estimated effort (story points or size) of backlog items (user stories or requirements) completed within the sprint. (Blue corresponds to the estimated effort of items not yet completed.) Velocity varies depending on team capacity, sprint over sprint. However, over time, the velocity should indicate a reliable average that can be used to forecast the full backlog. By minimizing the variability of backlog item size—effort or story points—you gain more reliable velocity metrics.

**Forecast tool** Use the forecast tool to get an idea of how many and which items you can complete within a sprint. By plugging in a velocity, you can see which items are within scope for the set of sprints the team selected. As shown here, a velocity of 15 indicates that it takes three sprints to complete the work shown.*... ## Query sprint scope changes

There isn't a sprint scope change chart or widget. But, you can query for work items added to a sprint or moved out of a sprint after the start of the sprint. Use the steps provided next.

## List work items added after the start of the sprint
1. Open the velocity chart for the team and choose the **Planned** bar for the sprint of interest. Use the Planned bar for a velocity chart widget or the team backlog velocity chart.
2. The Query Results page opens with a list of work items defined for the sprint at the start of the sprint, the first day of the sprint. This list is an itemized list of work item IDs.
3. Choose the **Editor** page to edit the query.
4. List the items that were added to the sprint after the sprint's start. To do so, change the query to add and change the following clauses:

   - Add a clause at the top to specify the Work Item Types of interest
   - Change the Operator for the ID Field to Not In.
   - Add the Iteration Path for the sprint of interest.
   - Add the Area Path for the team.

   The updated query should look similar to the following image.
5. Add **Created Date** as a column option, and sort by that field. View the existing work items that were added to the sprint and what newly created work items were added.

For more information, see Query fields, operators, and macros in Azure Boards.... ## List work items moved out of the sprint
1. Open the velocity chart for the team and choose the **Planned** bar for the sprint of interest. Use the Planned bar for a velocity chart widget or the team backlog velocity chart.
2. The Query Results page opens with a work item list defined for the sprint at the sprint's start, the first day of the sprint. This list is an itemized list of work item IDs.
3. Choose the **Editor** page to edit the query.
4. List the items that were moved out of the sprint after the sprint's start. To do so, change the query to add and change the following clauses:

   - Add a clause at the top to specify the Work Item Types of interest.
   - Add the Iteration Path for the sprint of interest and specify **Not Under** operator.
   - Add the Area Path for the team.

   The updated query should look similar to the following image.

For other options to determine changes to the sprint scope, see Query by date or current iteration, List work items moved out of a sprint.

## Next step

Schedule sprints

### 4. Azure Boards Complete Guide [2025] – Features & Best ...

**URL:** https://www.codeant.ai/blogs/azure-boards

# Azure Boards Complete Guide [2025]

### Amartya Jha

Founder & CEO, CodeAnt AI

Azure DevOps Boards is an agile project management tool within Microsoft’s Azure DevOps suite. It helps teams plan, track, and collaborate across the entire software development lifecycle.

With Boards, you get customizable Kanban-style boards, sprint backlogs, and dashboards that make work visible, whether you’re tracking a small feature or coordinating across multiple teams in an enterprise portfolio.

In this beginner’s guide, we’ll cover:

What Azure Boards are and how they work

How to create and use them effectively

Key features and use cases (Kanban vs Scrum)

Advanced tips and best practices for teams

How Boards fit into the larger DevOps process (and even AI-assisted workflows)

By the end, you’ll see how Azure Boards can improve your team’s productivity and drive faster, higher-quality delivery, a priority for developers, project managers, and engineering leaders alike.

But, first

*Check out this * **Azure DevOps AI Code Reviews** * that cut code review time and bugs by 50%.*... ## What Are Azure DevOps Boards?

Azure Boards is one of the five core services in the Azure DevOps platform (alongside Repos, Pipelines, Test Plans, and Artifacts).

Figure 1: Azure Boards workflow lifecycle

It’s essentially a work tracking system that allows teams to:

Organize and manage work items (user stories, tasks, bugs, features, epics)

Visualize progress through boards, backlogs, and dashboards

Collaborate in real time with discussions, attachments, and links

Trace work items end-to-end, connecting requirements to commits, pull requests, builds, and test results

Figure 2: Azure Boards hubs UI

### Features and Use Cases

Azure Boards adapts to many scenarios, thanks to its flexibility:

**Agile templates out of the box:**Basic, Agile, Scrum, and CMMI, each with predefined work item types and states. **Configurable boards:**Drag-and-drop Kanban boards and sprint taskboards tailored to your workflow. **Rich backlog management:**Prioritize and plan upcoming work with product backlogs and sprint planning tools. **Dashboards and reporting:**Track progress with burndown charts, velocity charts, and custom dashboards. **Traceability:**Link tasks to features, bugs to user stories, and all of it back to code changes for complete transparency.

Common use cases include managing product backlogs, sprint planning, bug tracking, and portfolio-level coordination across multiple teams.... ## Kanban vs. Scrum Boards in Azure DevOps

Azure Boards supports both

**Kanban** and **Scrum** methodologies, two of the most widely used agile approaches.

**Kanban Boards (flow-based):**

Continuous work tracking without fixed timeboxes

Cards move across columns (e.g., To Do → In Progress → Done)

Supports WIP limits and Cumulative Flow Diagrams (CFDs)

Best for continuous delivery teams or those handling unpredictable inbound work

**Scrum Boards (time-boxed):**

Tied to fixed-length sprints (e.g., 2 weeks)

Sprint backlog → broken down into tasks → tracked on a Sprint Taskboard

Includes capacity planning, burndown charts, and velocity tracking

Best for teams that prefer structured iterations and forecasting

Figure 3: Comparison of Kanban vs Scrum boards in Azure DevOps.

**Tip:** The same underlying work items can be viewed in different ways, backlogs, Kanban boards, or sprint boards, so teams can mix approaches if needed. This flexibility makes Azure Boards useful for both startups iterating fast and large enterprises aligning multiple teams.

You can check out Azure DevOps AI Code Reviews that helps you cut code review time and bugs by 50%.

Related reads:

7 Best Azure DevOps Code Review Tools in 2025

Azure Devops Automated Code Review with CodeAnt AI

The Code Review Challenge on Azure DevOps... ## Advanced Features of Azure DevOps Boards

Once you’re comfortable with the basics, Azure Boards offers advanced features that can take your project tracking to the next level. These tools improve visibility, highlight priorities, strengthen traceability, and unlock deeper analytics.

### 1. Swimlanes and Custom Columns

Swimlanes let you split your Kanban board into horizontal “tracks” for different categories of work. By default, everything goes into a single lane, but you can add lanes such as:

Expedite lane → for urgent, business-critical items.

Work type lanes → Features vs Tech Debt.

Customer lanes → if you serve multiple clients.

You can even set rules to route new work items into a specific swimlane (e.g., all Priority = 1 items go into Expedite).

Columns are just as flexible:

Add new stages (e.g.,

*Code Review*between *In Progress*and *Done*).

Use split columns (Doing/Done) to show handoffs clearly.

Apply WIP (Work-in-Progress) limits to keep flow healthy and avoid overloading a stage.

*Together, columns + swimlanes give you two-dimensional visibility: vertical = workflow stages, horizontal = categories/urgency.*

### 2. Linking Work Items for Traceability

Azure Boards is more than sticky notes on a wall—it’s a full traceability system. You can:

**Build hierarchies:**Epics → Features → User Stories → Tasks. Progress rolls up naturally. **Mark relationships:**Predecessors/Successors, Duplicates, Related. **Link to code:**Add work item IDs in commits/PRs (e.g.,

`Fixes AB#123`) and Boards automatically tie them together.

**Integrate with pipelines:**Work items can show which build or release included them. **Connect testing:**Link requirements to test cases and bugs.

*For managers, this means answering big questions instantly:* *“Which PRs closed this feature?”* *“Is this user story deployed to production yet?”*

No more manual chasing across repos and spreadsheets.... ### 3. Analytics and Reporting

Azure Boards comes with built-in reporting, and you can go deeper with the Analytics service:

**Built-in widgets & charts:**

Sprint burndown

Velocity charts

Cumulative Flow Diagram (CFD)

Cycle/Lead Time trends

**Dashboards:**Create custom team dashboards with live metrics (e.g., active bugs, backlog by priority). **Power BI integration:**For advanced reporting, velocity over quarters, bug burndown, or even forecasting sprint capacity. **Queries:**Flexible filters (e.g., all bugs closed in the last 30 days tagged “security”) that can be charted or exported. **Delivery Plans view:**Calendar-style roadmap across teams, perfect for program managers.

Key agile metrics available in Azure Boards:

Velocity (Scrum teams)

Cycle time / Lead time (Kanban teams)

Throughput (items delivered per sprint or week)

Bonus: Combine Azure Boards data with AI-driven tools like CodeAnt.ai to extend insights into code quality, PR cycle time, and DORA metrics (deployment frequency, change failure rate). This gives engineering leaders a 360° view of delivery health.

*With these features, Azure Boards goes from a simple task tracker to a powerful DevOps command center, connecting people, process, and code.*

Once you’re familiar with swimlanes, traceability, and analytics, the next step is putting it all into practice with proven habits. That’s where best practices come in... ## Best Practices for Using Azure DevOps Boards 2025

Azure DevOps Boards is flexible, but to unlock its full potential you need discipline and the right practices. Below are proven Azure Boards best practices that help teams deliver faster, maintain quality, and stay aligned.

### 1. Define Clear Work Items and Hierarchy

Write descriptive titles and acceptance criteria so everyone knows what “done” means.

Use the hierarchy (Epics → Features → Stories/Tasks) to keep work traceable from strategy to execution.

Example: Group stories under features to show how day-to-day work contributes to bigger business goals.

### 2. Groom and Prioritize the Backlog

Keep your backlog ordered by value and revisit it often.

Remove or refine outdated work items to avoid clutter.

A clean backlog makes sprint planning or Kanban replenishment easier and keeps teams aligned with priorities.

### 3. Plan Realistically and Limit WIP

For Scrum: use velocity and capacity tools in Azure Boards to plan sprints you can actually finish.

For Kanban: set WIP limits on columns to prevent multitasking overload.

Track with burndown charts or CFDs and adjust early if things slip.

### 4. Customize Boards to Match Your Workflow

Add or rename columns (e.g., Design → Dev → Review → Deploy) to reflect reality.

Use swimlanes for special cases (like an

*Expedite lane*for urgent bugs).

Apply tags or rules (e.g., “TechDebt”, “Security”) so you can filter and track by work type.... ## Conclusion: Why Azure Boards Should Be Your Team’s Backbone

Azure DevOps Boards is more than a project management tool, it’s the backbone of modern software delivery. When paired with CI/CD, analytics, and AI-driven quality checks, it transforms how teams plan, build, and ship software.

If you’re serious about:

Accelerating delivery cycles without sacrificing quality

Building secure, compliant pipelines

Driving data-backed engineering decisions

Keeping dev, ops, and business fully aligned

…then Azure Boards should be at the core of your DevOps toolchain.

Ready to go beyond basic tracking? Try integrating Azure DevOps with CodeAnt AI to add automated code reviews, security scanning, and AI-powered quality gates directly into your pipelines.

With the right setup, every item you move to “Done” will truly mean done, tested, reviewed, and production-ready.

### 5. Implement Scrum practices for your team in Azure Boards

**URL:** https://learn.microsoft.com/en-us/azure/devops/boards/sprints/scrum-overview?view=azure-devops

# Implement Scrum practices for your team in Azure Boards

- 2024-11-04

Feedback

**Azure DevOps Services | Azure DevOps Server 2022 | Azure DevOps Server 2020**

Your Sprints tools include a filtered backlog based on an Iteration Path and a similarly filtered taskboard. These tools are useful for implementing Scrum practices. With Scrum, you can schedule and plan sprints, update your taskboard, and monitor your sprint burndown.

Scrum methods use Iteration Paths, also referred to as sprints, to plan work to for a team within a specific time period and cadence. To get started, several sprints are predefined for your team. If you're new to Scrum, get an overview from What is Scrum?.

Note

If you don't see the desired work items on your backlog or board, see Create and manage your backlog. For more information, see What is Azure Boards?

## Use Azure Boards to implement Scrum

The general sequence of steps for implementing Scrum using Azure Boards is as follows:

### 1. Configure teams and sprints
1. Define project-level Iteration Paths and set dates
2. (Optional) Add project-level Area Paths (Or, add an area path when you configure each team)
3. Add teams
4. Select team-level Iteration Paths.

### 2. Create team backlog
1. Create and organize your team backlog.
2. (Optional) Forecast your team backlog.

### 3. Implement a sprint

Quickly assign work items to a sprint by dragging and dropping them from the product backlog to the sprint.

1. Assign backlog items to a sprint
2. Add tasks to backlog items
3. Set sprint capacity
4. Adjust work to fit sprint capacity
5. (Optional) Share your sprint plan
6. Update the Taskboard
7. Monitor your sprint burndown... ## Close out a sprint
1. End of sprint activities
2. Sprint retrospective meetings

## Sprint backlogs and Taskboards overview

Sprint backlogs and Taskboards provide a filtered view of work items a team assigned to a specific iteration path, or sprint. Sprints are defined for a project and then selected by teams. From your backlog, you can map work to an iteration path using drag-and-drop, and then view that work in a separate **sprint backlog**.

## How selected sprints show up on the backlog

Each sprint that you select for your team provides access to a sprint backlog, taskboard, and other Agile tools for planning and tracking work.

1. Gain an overview of your sprint planning by turning on the **Planning** view option. From the product backlog or any sprint backlog, choose the view options icon and select **Planning**.

   Note

   The Planning pane only shows the current sprint and the next 10 future sprints in the list, even if more have been selected for the team.

   The set of sprints selected for your team appears. If you don't see any sprints listed, you can add sprints or select existing sprints for your team's use. To learn how, see Define sprints.
2. To select a sprint backlog, you can choose one of the sprint links from the **Planning** pane, or from a Sprint backlog, choose a sprint from the sprint selector.... ## Track team capacity

Once you define iteration (sprint) paths and configure team iterations, you can start using the following tools to plan your sprint.

At the start of each sprint, plan the work that your team can commit to. The three Agile tools that support this work include the sprint backlog, capacity planning, and capacity bars. The sprint backlog contains a filtered subset of backlog items whose iteration path corresponds to the current sprint.

### Team capacity planning tool

By setting team capacity, the team knows exactly the total number of work hours or days the team has for each sprint. With this tool, you set individual team member capacity and days off. And, conveniently, you can set holidays or shared days off taken by the entire team.

Setting capacity for each team member working during a sprint causes the capacity bar for that individual to appear.

For more information, see Set capacity for the team and team members.

### Individual and team capacity bars

With capacity bars, you can quickly see who is over, at, or under capacity. Capacity bars update with each of these activities:

- Tasks are assigned with nonzero remaining work
- Change in remaining work
- Date change within the sprint cycle. Individual and team capacity always reflects their capacity from the current day until the end of the sprint.

Here's how to interpret the capacity colors:... ## Update tasks and monitor burndown

During a sprint, use the taskboard and sprint burndown chart to track their progress. Your sprint burndown chart provides you with an at-a-glance visual to determine if your team is on track to meet their sprint plan.

**Taskboard** Your Taskboard provides an interactive progress board for work required to complete the sprint backlog. During your sprint, update the status of tasks and the remaining work for each task.

Updating tasks daily or several times a week yields a smoother burndown chart.

**Sprint burndown chart**

Use the sprint burndown chart to mitigate risk and check for scope creep throughout your sprint cycle. The burndown chart reflects the progress made by your team in completing all the work they estimated during their sprint planning meeting.

The ideal trend line always indicates a steady burndown. The blue area, however, represents what's actually going on. It shows the buildup of work as team members add tasks and the reduction of work as team members complete those tasks.... ## Use velocity and forecast tools to predict work effort

Use sprint planning and tracking tools for each sprint. Also, use the velocity and forecast tools to estimate work that can be completed in future sprints.

Velocity provides a useful metric for gaining insight into how much work your team can complete during a sprint cycle. And, the forecast tool provides a means for determining how much work your team can complete within a sprint. This amount is based on a specified team velocity.

After several sprints, use the Velocity chart and Forecast tool tool to estimate work that can be accomplished in future sprints.

**Velocity chart** Each team is associated with one and only one velocity chart. The green bar within the chart indicates the total estimated effort (story points or size) of backlog items (user stories or requirements) completed within the sprint. (Blue corresponds to the estimated effort of items not yet completed.) Velocity varies depending on team capacity, sprint over sprint. However, over time, the velocity should indicate a reliable average that can be used to forecast the full backlog. By minimizing the variability of backlog item size—effort or story points—you gain more reliable velocity metrics.

**Forecast tool** Use the forecast tool to get an idea of how many and which items you can complete within a sprint. By plugging in a velocity, you can see which items are within scope for the set of sprints the team selected. As shown here, a velocity of 15 indicates that it takes three sprints to complete the work shown.*... ## Query sprint scope changes

There isn't a sprint scope change chart or widget. But, you can query for work items added to a sprint or moved out of a sprint after the start of the sprint. Use the steps provided next.

## List work items added after the start of the sprint
1. Open the velocity chart for the team and choose the **Planned** bar for the sprint of interest. Use the Planned bar for a velocity chart widget or the team backlog velocity chart.
2. The Query Results page opens with a list of work items defined for the sprint at the start of the sprint, the first day of the sprint. This list is an itemized list of work item IDs.
3. Choose the **Editor** page to edit the query.
4. List the items that were added to the sprint after the sprint's start. To do so, change the query to add and change the following clauses:

   - Add a clause at the top to specify the Work Item Types of interest
   - Change the Operator for the ID Field to Not In.
   - Add the Iteration Path for the sprint of interest.
   - Add the Area Path for the team.

   The updated query should look similar to the following image.
5. Add **Created Date** as a column option, and sort by that field. View the existing work items that were added to the sprint and what newly created work items were added.

For more information, see Query fields, operators, and macros in Azure Boards.... ## List work items moved out of the sprint
1. Open the velocity chart for the team and choose the **Planned** bar for the sprint of interest. Use the Planned bar for a velocity chart widget or the team backlog velocity chart.
2. The Query Results page opens with a work item list defined for the sprint at the sprint's start, the first day of the sprint. This list is an itemized list of work item IDs.
3. Choose the **Editor** page to edit the query.
4. List the items that were moved out of the sprint after the sprint's start. To do so, change the query to add and change the following clauses:

   - Add a clause at the top to specify the Work Item Types of interest.
   - Add the Iteration Path for the sprint of interest and specify **Not Under** operator.
   - Add the Area Path for the team.

   The updated query should look similar to the following image.

For other options to determine changes to the sprint scope, see Query by date or current iteration, List work items moved out of a sprint.

## Next step

Schedule sprints

## Metadata

```json
{
  "planId": "plan_44",
  "executionTime": 57502,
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

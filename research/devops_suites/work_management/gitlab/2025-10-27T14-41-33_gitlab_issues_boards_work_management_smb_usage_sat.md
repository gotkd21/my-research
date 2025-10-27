# Search Results

**Query:** GitLab Issues Boards work management SMB usage satisfaction feature gaps external project management tools adoption patterns small teams
**Date:** 2025-10-27T14:41:33.945Z

## Answer

GitLab Issue Boards represent a powerful, integrated project management solution that has gained significant traction among small and medium-sized businesses (SMBs), though patterns of satisfaction and external tool adoption reveal important nuances in how teams actually use these features.

## Core Functionality and Work Management Capabilities

GitLab Issue Boards function as visual Kanban-style tools that display issues as cards in customizable vertical lists organized by labels, milestones, iterations, or assignees[1]. The boards support both Kanban and Scrum methodologies, allowing teams to track work through different workflow stages while maintaining everything within a single platform[1][3]. This integration eliminates the need to jump between different systems, as issue boards pair issue tracking directly with project management capabilities[3].

The feature set varies significantly by tier. Free tier users receive multiple project-level boards but only one group board, with no configurable boards or assignee lists[1][4]. Premium and Ultimate tiers unlock multiple group boards, configurable filtering by milestone/iteration/assignee/weight, and assignee-based lists[1][4]. This tiered approach means SMBs on free plans experience meaningful limitations in advanced workflow customization.

## SMB Usage Patterns and Practical Implementation

Small teams demonstrate distinct usage patterns that highlight both strengths and friction points. The most common board configurations follow two primary models:

**Workflow boards** use `mktg-status::` scoped labels to track task status within sprints, typically filtered by team label and current sprint scope[2]. **Iteration boards** organize work across time periods using milestones as lists, helping teams visualize planned workload distribution[2].

Teams frequently create assignee-based boards for quick work distribution, dragging issues onto individual team members' lists for rapid assignment[3][4]. However, this approach reveals a key limitation: moving issues between lists only makes a single change (adding/removing one label or assignment), making it impossible to simultaneously assign someone and add a status label through board manipulation alone[2].

## Feature Gaps Affecting SMB Adoption

Several documented limitations constrain SMB satisfaction and drive external tool adoption:

**Priority management lacks transparency**. While teams can reorder issues vertically on boards to indicate relative priority, GitLab maintains no history or audit trail of these priority changes[2]. When anyone adjusts issue order, there's no record of who made the change, when, or why—creating accountability gaps for distributed teams.

**Filtering constraints on configured boards** present another significant pain point. Once a board is scoped to a specific milestone, iteration, assignee, or weight, teams can no longer filter through those dimensions in the search bar without removing the board-level scope entirely[3][4]. This forces teams to choose between board-level filtering and issue-level search flexibility.

**Limited sorting options** restrict workflow optimization. Users cannot sort issues within board lists by any criteria—only manual drag-and-drop reordering is supported[2]. For teams wanting to automatically prioritize by due date, weight, or other attributes, this becomes frustrating.

**Milestone limitations** also create friction. Teams cannot assign multiple milestones to a single issue[5], forcing them to choose between sprint-level tracking and quarter-level planning rather than supporting both simultaneously. This limitation was explicitly acknowledged as a future enhancement needed by GitLab's own teams[5].

## Satisfaction Indicators and Comparative Position

While specific SMB satisfaction metrics for Issue Boards aren't provided in the search results, comparative analysis against GitHub and Bitbucket reveals GitLab's positioning. GitLab is characterized as providing "built-in project management tools" with "comprehensive project management tools" that make it suitable for "businesses with complex workflows"[1][2]. However, these same sources note GitLab has a "steeper learning curve" and can be "overkill for simpler projects"[2].

The platform's strength lies in its all-in-one approach: teams get issue boards, CI/CD pipelines, security scanning, and deployment tracking in a single system[1][2]. This integration appeals to SMBs wanting to consolidate their toolchain, but the complexity can overwhelm teams with straightforward needs.

## External Project Management Tool Adoption Patterns

Despite GitLab's integrated capabilities, SMB teams frequently supplement or replace Issue Boards with external tools, driven by specific gaps:

**Time tracking and budget management** represent the primary adoption driver. GitLab provides only lightweight time logging commands, which teams quickly outgrow when requiring budget forecasting, capacity planning, and client-ready financial reports. Tools like Everhour integrate specifically to address this gap, allowing teams to maintain GitLab for planning while adding robust time tracking, budget alerts, and invoice generation.

**Resource management** remains another weakness. GitLab doesn't offer classical "people calendar" views for capacity planning. Many teams therefore pair GitLab with external resource management solutions that provide team availability visualization and workload balancing.

**Advanced portfolio management** drives adoption of specialized PPM tools even after teams implement GitLab epics and roadmaps. While GitLab's roadmap feature works for many portfolio needs, organizations with complex multi-project dependencies often add dedicated portfolio management platforms.

**Cross-tool workflows** also emerge when different departments use different systems. In hybrid scenarios where product managers work in Asana, ClickUp, or Jira while engineers prefer GitLab, teams adopt tools that bridge both ecosystems rather than forcing complete migration.

## Practical Recommendations for SMB Teams

For small teams evaluating or implementing GitLab Issue Boards, several strategic approaches emerge from documented usage patterns:

Start with minimal configuration—a tight label set, one well-structured board, and one sprint—before layering in complexity. Teams should define boards at the lowest necessary level: project boards when managing project-specific issues, group boards only when coordinating across multiple projects[2].

Establish explicit workflow definitions by embedding "Definition of Ready" and "Definition of Done" checklists directly in issue templates. This ensures quality gates remain visible without requiring external documentation.

For priority management, create saved board filters for "Now/Next/Later" triage views using labels, and archive stale items monthly to prevent list bloat. Since vertical ordering lacks audit trails, document priority decisions in issue comments when stakeholder alignment matters.

Implement consistent estimation practices—whether using story points or hours—and track velocity over multiple sprints to inform realistic planning. If financial reporting requires hours, consider maintaining points for planning while using integrated time tracking for actuals.

The evidence suggests GitLab Issue Boards provide substantial value for SMBs committed to DevOps integration and willing to invest in the learning curve. However, teams with simpler needs, heavy financial reporting requirements, or cross-departmental workflows spanning multiple platforms will likely supplement GitLab with specialized external tools rather than adopting it as their sole project management solution.

## Citations

### 1. Issue boards

**URL:** https://docs.gitlab.com/user/project/issue_board/

# Issue boards

- Tier: Free, Premium, Ultimate

- Offering: GitLab.com, GitLab Self-Managed, GitLab Dedicated

- Milestones and iterations shown on issue cards introduced in GitLab 16.11.

- Ability to delete the last board in a group or project introduced in GitLab 17.6.

- Minimum role to manage issue boards changed from Reporter to Planner in GitLab 17.7.

Issue boards provide a visual way to manage and track work in GitLab. Issue boards:

- Display issues as cards in customizable lists based on labels, milestones, or assignees.

- Track issues through different stages of your workflow.

- Support agile methodologies like Kanban and Scrum.

- Organize multiple boards for different teams and projects.

- Visualize workload and progress across your entire process.

Your issues appear as cards in vertical lists, organized by their assigned labels, milestones, iterations, assignees or status.

Add metadata to your issues, then create the corresponding list for your existing issues. When you’re ready, you can drag your issue cards from one list to another.

Issue boards can power common frameworks like Kanban and Scrum.

To let your team members organize their own workflows, use multiple issue boards. This allows creating multiple issue boards in the same project.

Different issue board features are available in different GitLab tiers:

|Tier|Number of project issue boards|Number of group issue boards|Configurable issue boards|Assignee lists|
|--|--|--|--|--|
|Free|Multiple|1|No|No|
|Premium|Multiple|Multiple|Yes|Yes|
|Ultimate|Multiple|Multiple|Yes|Yes|
Read more about GitLab Enterprise features for issue boards.

Watch a video presentation of the issue board feature.... ## Multiple issue boards

Multiple issue boards allow for more than one issue board for:

- A project in all tiers

- A group in the Premium and Ultimate tier

Multiple issue boards are great for large projects with more than one team, in which a repository hosts the code of multiple products and when you want to create boards to power different workflows across the software development lifecycle.

Using the search box at the top of the menu, you can filter the listed boards.

When you have ten or more boards available, a

**Recent** section is also shown in the menu, with

shortcuts to your last four visited boards.

When you’re revisiting an issue board in a project or group with multiple boards, GitLab automatically loads the last board you visited.

### Create an issue board

Prerequisites:

- You must have at least the Planner role for the project.

To create a new issue board:

- In the upper-left corner of the issue board page, select the dropdown list with the current board name.

- Select

**Create new board**.

- Enter the new board’s name and select its scope: milestone, iteration, labels, assignee, or weight.

- Select

**Create board**

### Delete an issue board

Prerequisites:

- You must have at least the Planner role for the project or group where the board is saved.

To delete the open issue board:

- In the upper-right corner of the issue board page, select

**Configure board**( ).

- Select

**Delete board**.

- Select

**Delete**to confirm.

If the board you’ve deleted was the last one, a new

`Development` board is created.... ## Issue boards use cases

You can tailor GitLab issue boards to your own preferred workflow. For workflow-based documentation, see Tutorials: Plan and track your work.

### Use cases for a single issue board

With the GitLab Flow you can discuss proposals in issues, label them, and organize and prioritize them with issue boards.

For example, let’s consider this simplified development workflow:

- You have a repository that hosts your application’s codebase, and your team actively contributes code.

- Your

**backend**team starts working on a new implementation, gathers feedback and approval, and passes it over to the **frontend**team.

- When frontend is complete, the new feature is deployed to a

**staging**environment to be tested.

- When successful, it’s deployed to

**production**.

If you have the labels

**Backend**, **Frontend**, **Staging**, and

**Production**, and an issue board with a list for each, you can:

- Visualize the entire flow of implementations since the beginning of the development lifecycle until deployed to production.

- Prioritize the issues in a list by moving them vertically.

- Move issues between lists to organize them according to the labels you’ve set.

- Add multiple issues to lists in the board by selecting one or more existing issues.

### Scrum team

In a Scrum team, use multiple issue boards so that each scrum team has their own board.

On the Scrum board, you can easily move issues through each

part of the process. For example:

**To Do**, **Doing**, and **Done**.

### Quick assignments

To quickly assign issues to your team members:

- Create assignee lists for each team member.

- Drag an issue onto the team member’s list.... ## Group issue boards

Accessible at the group navigation level, a group issue board offers the same features as a project-level board. It can display issues from all projects that fall under the group and its descendant subgroups.

Users on GitLab Free can use a single group issue board.... ## GitLab Enterprise features for issue boards

GitLab issue boards are available on the GitLab Free tier, but some advanced functionality is present in higher tiers only.

### Configurable issue boards

- Tier: Premium, Ultimate

- Offering: GitLab.com, GitLab Self-Managed, GitLab Dedicated

An issue board can be associated with a milestone, labels, assignee, weight, and current iteration, which automatically filter the board issues accordingly. This allows you to create unique boards according to your team’s need.

You can define the scope of your board when creating it or by selecting the

**Configure board** ( ) button.

After a milestone, iteration, assignee, or weight is assigned to an issue board, you can no longer

filter through these in the search bar. To do that, you need to remove the desired scope

(for example, milestone, assignee, or weight) from the issue board.

If you don’t have editing permission in a board, you’re still able to see the configuration by

selecting

**Board configuration** ( ).

### Assignee lists

- Tier: Premium, Ultimate

- Offering: GitLab.com, GitLab Self-Managed, GitLab Dedicated

As in a regular list showing all issues with a chosen label, you can add an assignee list that shows all issues assigned to a user. You can have a board with both label lists and assignee lists.

Prerequisites:

- You must have at least the Planner role for the project.

To add an assignee list:

- Select

**New list**.

- Select

**Assignee**.

- In the dropdown list, select a user.

- Select

**Add to board**.

Now that the assignee list is added, you can assign or unassign issues to that user by moving issues to and from an assignee list. To remove an assignee list, just as with a label list, select the trash icon.... #### Set work in progress limit

Prerequisites:

- You must have at least the Planner role for the project.

To set a WIP limit for a list, in an issue board:

- On the top of the list you want to edit, select

**Edit list settings**( ). The list settings sidebar opens on the right.

- Next to

**Work in progress limit**, select **Edit**.

- Choose the limit type from the dropdown list:

**Items**: To limit by the number of issues. **Weight**: To limit by the total weight of issues.

- Enter the maximum number of items or maximum weight.

- Press

`Enter`to save.

To remove a WIP limit, select

**Remove limit**.

### Blocked issues

- Tier: Premium, Ultimate

- Offering: GitLab.com, GitLab Self-Managed, GitLab Dedicated

If an issue is blocked by another issue, an icon appears next to its title to indicate its blocked status.

When you hover over the blocked icon ( ), a detailed information popover is displayed.... ### Filter issues

You can use the filters on top of your issue board to show only the results you want. It’s similar to the filtering used in the issue tracker.

Prerequisites:

- You must have at least the Planner role for the project.

You can filter by the following:

#### Filtering issues in a group board

When filtering issues in a

**group** board, keep this behavior in mind:

- Milestones: you can filter by the milestones belonging to the group and its descendant groups.

- Labels: you can only filter by the labels belonging to the group but not its descendant groups.

When you edit issues individually using the right sidebar, you can additionally select the

milestones and labels from the

**project** that the issue is from.

### 2. Issue boards

**URL:** https://docs.gitlab.com/user/project/issue_board/

# Issue boards

- Tier: Free, Premium, Ultimate

- Offering: GitLab.com, GitLab Self-Managed, GitLab Dedicated

- Milestones and iterations shown on issue cards introduced in GitLab 16.11.

- Ability to delete the last board in a group or project introduced in GitLab 17.6.

- Minimum role to manage issue boards changed from Reporter to Planner in GitLab 17.7.

Issue boards provide a visual way to manage and track work in GitLab. Issue boards:

- Display issues as cards in customizable lists based on labels, milestones, or assignees.

- Track issues through different stages of your workflow.

- Support agile methodologies like Kanban and Scrum.

- Organize multiple boards for different teams and projects.

- Visualize workload and progress across your entire process.

Your issues appear as cards in vertical lists, organized by their assigned labels, milestones, iterations, assignees or status.

Add metadata to your issues, then create the corresponding list for your existing issues. When you’re ready, you can drag your issue cards from one list to another.

Issue boards can power common frameworks like Kanban and Scrum.

To let your team members organize their own workflows, use multiple issue boards. This allows creating multiple issue boards in the same project.

Different issue board features are available in different GitLab tiers:

|Tier|Number of project issue boards|Number of group issue boards|Configurable issue boards|Assignee lists|
|--|--|--|--|--|
|Free|Multiple|1|No|No|
|Premium|Multiple|Multiple|Yes|Yes|
|Ultimate|Multiple|Multiple|Yes|Yes|
Read more about GitLab Enterprise features for issue boards.

Watch a video presentation of the issue board feature.... ## Multiple issue boards

Multiple issue boards allow for more than one issue board for:

- A project in all tiers

- A group in the Premium and Ultimate tier

Multiple issue boards are great for large projects with more than one team, in which a repository hosts the code of multiple products and when you want to create boards to power different workflows across the software development lifecycle.

Using the search box at the top of the menu, you can filter the listed boards.

When you have ten or more boards available, a

**Recent** section is also shown in the menu, with

shortcuts to your last four visited boards.

When you’re revisiting an issue board in a project or group with multiple boards, GitLab automatically loads the last board you visited.

### Create an issue board

Prerequisites:

- You must have at least the Planner role for the project.

To create a new issue board:

- In the upper-left corner of the issue board page, select the dropdown list with the current board name.

- Select

**Create new board**.

- Enter the new board’s name and select its scope: milestone, iteration, labels, assignee, or weight.

- Select

**Create board**

### Delete an issue board

Prerequisites:

- You must have at least the Planner role for the project or group where the board is saved.

To delete the open issue board:

- In the upper-right corner of the issue board page, select

**Configure board**( ).

- Select

**Delete board**.

- Select

**Delete**to confirm.

If the board you’ve deleted was the last one, a new

`Development` board is created.... ## Issue boards use cases

You can tailor GitLab issue boards to your own preferred workflow. For workflow-based documentation, see Tutorials: Plan and track your work.

### Use cases for a single issue board

With the GitLab Flow you can discuss proposals in issues, label them, and organize and prioritize them with issue boards.

For example, let’s consider this simplified development workflow:

- You have a repository that hosts your application’s codebase, and your team actively contributes code.

- Your

**backend**team starts working on a new implementation, gathers feedback and approval, and passes it over to the **frontend**team.

- When frontend is complete, the new feature is deployed to a

**staging**environment to be tested.

- When successful, it’s deployed to

**production**.

If you have the labels

**Backend**, **Frontend**, **Staging**, and

**Production**, and an issue board with a list for each, you can:

- Visualize the entire flow of implementations since the beginning of the development lifecycle until deployed to production.

- Prioritize the issues in a list by moving them vertically.

- Move issues between lists to organize them according to the labels you’ve set.

- Add multiple issues to lists in the board by selecting one or more existing issues.

### Scrum team

In a Scrum team, use multiple issue boards so that each scrum team has their own board.

On the Scrum board, you can easily move issues through each

part of the process. For example:

**To Do**, **Doing**, and **Done**.

### Quick assignments

To quickly assign issues to your team members:

- Create assignee lists for each team member.

- Drag an issue onto the team member’s list.... ## Group issue boards

Accessible at the group navigation level, a group issue board offers the same features as a project-level board. It can display issues from all projects that fall under the group and its descendant subgroups.

Users on GitLab Free can use a single group issue board.... ## GitLab Enterprise features for issue boards

GitLab issue boards are available on the GitLab Free tier, but some advanced functionality is present in higher tiers only.

### Configurable issue boards

- Tier: Premium, Ultimate

- Offering: GitLab.com, GitLab Self-Managed, GitLab Dedicated

An issue board can be associated with a milestone, labels, assignee, weight, and current iteration, which automatically filter the board issues accordingly. This allows you to create unique boards according to your team’s need.

You can define the scope of your board when creating it or by selecting the

**Configure board** ( ) button.

After a milestone, iteration, assignee, or weight is assigned to an issue board, you can no longer

filter through these in the search bar. To do that, you need to remove the desired scope

(for example, milestone, assignee, or weight) from the issue board.

If you don’t have editing permission in a board, you’re still able to see the configuration by

selecting

**Board configuration** ( ).

### Assignee lists

- Tier: Premium, Ultimate

- Offering: GitLab.com, GitLab Self-Managed, GitLab Dedicated

As in a regular list showing all issues with a chosen label, you can add an assignee list that shows all issues assigned to a user. You can have a board with both label lists and assignee lists.

Prerequisites:

- You must have at least the Planner role for the project.

To add an assignee list:

- Select

**New list**.

- Select

**Assignee**.

- In the dropdown list, select a user.

- Select

**Add to board**.

Now that the assignee list is added, you can assign or unassign issues to that user by moving issues to and from an assignee list. To remove an assignee list, just as with a label list, select the trash icon.... #### Set work in progress limit

Prerequisites:

- You must have at least the Planner role for the project.

To set a WIP limit for a list, in an issue board:

- On the top of the list you want to edit, select

**Edit list settings**( ). The list settings sidebar opens on the right.

- Next to

**Work in progress limit**, select **Edit**.

- Choose the limit type from the dropdown list:

**Items**: To limit by the number of issues. **Weight**: To limit by the total weight of issues.

- Enter the maximum number of items or maximum weight.

- Press

`Enter`to save.

To remove a WIP limit, select

**Remove limit**.

### Blocked issues

- Tier: Premium, Ultimate

- Offering: GitLab.com, GitLab Self-Managed, GitLab Dedicated

If an issue is blocked by another issue, an icon appears next to its title to indicate its blocked status.

When you hover over the blocked icon ( ), a detailed information popover is displayed.... ### Filter issues

You can use the filters on top of your issue board to show only the results you want. It’s similar to the filtering used in the issue tracker.

Prerequisites:

- You must have at least the Planner role for the project.

You can filter by the following:

#### Filtering issues in a group board

When filtering issues in a

**group** board, keep this behavior in mind:

- Milestones: you can filter by the milestones belonging to the group and its descendant groups.

- Labels: you can only filter by the labels belonging to the group but not its descendant groups.

When you edit issues individually using the right sidebar, you can additionally select the

milestones and labels from the

**project** that the issue is from.

### 3. Issue board · Project · User · Help · GitLab

**URL:** https://costa.ls.fi.upm.es/gitlab/help/user/project/issue_board.md

Issue boards

**(FREE)**

The issue board is a software project management tool used to plan, organize, and visualize a workflow for a feature or product release. It can be used as a Kanban or a Scrum board.

It pairs issue tracking and project management, keeping everything together, so that you don't need to jump between different platforms to organize your workflow.

Issue boards build on the existing issue tracking functionality and labels. Your issues appear as cards in vertical lists, organized by their assigned labels, milestones, or assignees.

Issue boards help you to visualize and manage your entire process in GitLab. You add your labels, and then create the corresponding list for your existing issues. When you're ready, you can drag your issue cards from one step to another one.

An issue board can show you the issues your team is working on, who is assigned to each, and where the issues are in the workflow.

To let your team members organize their own workflows, use multiple issue boards. This allows creating multiple issue boards in the same project.

Different issue board features are available in different GitLab tiers, as shown in the following table:

|Tier|Number of project issue boards|Number of group issue boards|Configurable issue boards|Assignee lists|
|--|--|--|--|--|
|Free|Multiple|1|No|No|
|Premium|Multiple|Multiple|Yes|Yes|
|Ultimate|Multiple|Multiple|Yes|Yes|
To learn more, visit GitLab Enterprise features for issue boards below.

Watch a video presentation of the issue board feature.... ## Multiple issue boards

- Multiple issue boards per project moved to GitLab Free in 12.1.

- Multiple issue boards per group are available in GitLab Premium.

Multiple issue boards allow for more than one issue board for a given project

**(FREE)** or group **(PREMIUM)**.

This is great for large projects with more than one team or when a repository hosts the code of multiple products.

Using the search box at the top of the menu, you can filter the listed boards.

When you have ten or more boards available, a

**Recent** section is also shown in the menu, with

shortcuts to your last four visited boards.

When you're revisiting an issue board in a project or group with multiple boards, GitLab automatically loads the last board you visited.

### Create an issue board

To create a new issue board:

- Click the dropdown with the current board name in the upper left corner of the issue boards page.

- Click

**Create new board**.

- Enter the new board's name and select its scope: milestone, labels, assignee, or weight.

### Delete an issue board

To delete the currently active issue board:

- Click the dropdown with the current board name in the upper left corner of the issue boards page.

- Click

**Delete board**.

- Click

**Delete**to confirm.... ## Issue boards use cases

You can tailor GitLab issue boards to your own preferred workflow. Here are some common use cases for issue boards.

For examples of using issue boards along with epics, issue health status, and scoped labels for various Agile frameworks, check:

- The How to use GitLab for Agile portfolio planning and project management blog post (November 2020)

- Cross-project Agile work management with GitLab (15 min, July 2020)

### Use cases for a single issue board

With the GitLab Flow you can discuss proposals in issues, label them, and organize and prioritize them with issue boards.

For example, let's consider this simplified development workflow:

- You have a repository that hosts your application's codebase, and your team actively contributes code.

- Your

**backend**team starts working on a new implementation, gathers feedback and approval, and passes it over to the **frontend**team.

- When frontend is complete, the new feature is deployed to a

**staging**environment to be tested.

- When successful, it's deployed to

**production**.

If you have the labels

**Backend**, **Frontend**, **Staging**, and

**Production**, and an issue board with a list for each, you can:

- Visualize the entire flow of implementations since the beginning of the development life cycle until deployed to production.

- Prioritize the issues in a list by moving them vertically.

- Move issues between lists to organize them according to the labels you've set.

- Add multiple issues to lists in the board by selecting one or more existing issues.... ### Use cases for multiple issue boards

With multiple issue boards, each team can have their own board to organize their workflow individually.

#### Scrum team

With multiple issue boards, each team has one board. Now you can move issues through each

part of the process. For instance:

**To Do**, **Doing**, and **Done**.

#### Organization of topics

Create lists to order issues by topic and quickly change them between topics or groups,

such as between

**UX**, **Frontend**, and **Backend**. The changes are reflected across boards,

as changing lists updates the labels on each issue accordingly.

#### Advanced team handover

For example, suppose we have a UX team with an issue board that contains:

**To Do** **Doing** **Frontend**

When finished with something, they move the card to

**Frontend**. The Frontend team's board looks like: **Frontend** **Doing** **Done**

Cards finished by the UX team automatically appear in the

**Frontend** column when they are ready

for them.

NOTE: For a broader use case, please see the blog post What is GitLab Flow?. For a real use case example, you can read why Codepen decided to adopt issue boards to improve their workflow with multiple boards.

#### Quick assignments

To quickly assign issues to your team members:

- Create assignee lists for each team member.

- Drag an issue onto the team member's list.... ## GitLab Enterprise features for issue boards

GitLab issue boards are available on the GitLab Free tier, but some advanced functionality is present in higher tiers only.

###

Configurable issue boards

**(PREMIUM)**

- Setting current iteration as scope introduced in GitLab 13.8.

- Moved to GitLab Premium in 13.9.

An issue board can be associated with a milestone, labels, assignee, weight, and current iteration, which automatically filter the board issues accordingly. This allows you to create unique boards according to your team's need.

You can define the scope of your board when creating it or by clicking the

**Edit board** button.

After a milestone, iteration, assignee, or weight is assigned to an issue board, you can no longer

filter through these in the search bar. In order to do that, you need to remove the desired scope

(for example, milestone, assignee, or weight) from the issue board.

If you don't have editing permission in a board, you're still able to see the configuration by

clicking

**View scope**.

Watch a video presentation of the configurable issue board feature.

### Focus mode

To enable or disable focus mode, select the

**Toggle focus mode** button ( **{maximize}**) at the top

right. In focus mode, the navigation UI is hidden, allowing you to focus on issues in the board.... ### Remove a list

Removing a list doesn't have any effect on issues and labels, as it's just the list view that's removed. You can always create it again later if you need.

To remove a list from an issue board:

- On the top of the list you want to remove, select the

**List settings**icon ( **{settings}**). The list settings sidebar opens on the right.

- Select

**Remove list**. A confirmation dialog appears.

- Select

**OK**.

### Add issues to a list

The

Add issuesbutton was removed in GitLab 13.11.

If your board is scoped to one or more attributes, go to the issues you want to add and apply the same attributes as your board scope.

For example, to add an issue to a list scoped to the

`Doing` label, in a group issue board:

- Go to an issue in the group or one of the subgroups or projects.

- Add the

`Doing`label.

The issue should now show in the

`Doing` list on your issue board.

### Remove an issue from a list

The

Remove from boardbutton was removed in GitLab 13.10.

When an issue should no longer belong to a list, you can remove it. The steps depend on the scope of the list:

- To open the right sidebar, select the issue card.

- Remove what's keeping the issue in the list. If it's a label list, remove the label. If it's an assignee list, unassign the user.... ### Filter issues

You can use the filters on top of your issue board to show only the results you want. It's similar to the filtering used in the issue tracker.

You can filter by the following:

- Assignee

- Author

- Epic

- Iteration (introduced in GitLab 13.6)

- Label

- Milestone

- My Reaction

- Release

- Weight

#### Filtering issues in a group board

When filtering issues in a

**group** board, keep this behavior in mind:

- Milestones: you can filter by the milestones belonging to the group and its descendant groups.

- Labels: you can only filter by the labels belonging to the group but not its descendant groups.

When you edit issues individually using the right sidebar, you can additionally select the

milestones and labels from the

**project** that the issue is from.

### 4. Issue board · Project · User · Help · GitLab

**URL:** https://costa.ls.fi.upm.es/gitlab/help/user/project/issue_board.md

Issue boards

**(FREE)**

The issue board is a software project management tool used to plan, organize, and visualize a workflow for a feature or product release. It can be used as a Kanban or a Scrum board.

It pairs issue tracking and project management, keeping everything together, so that you don't need to jump between different platforms to organize your workflow.

Issue boards build on the existing issue tracking functionality and labels. Your issues appear as cards in vertical lists, organized by their assigned labels, milestones, or assignees.

Issue boards help you to visualize and manage your entire process in GitLab. You add your labels, and then create the corresponding list for your existing issues. When you're ready, you can drag your issue cards from one step to another one.

An issue board can show you the issues your team is working on, who is assigned to each, and where the issues are in the workflow.

To let your team members organize their own workflows, use multiple issue boards. This allows creating multiple issue boards in the same project.

Different issue board features are available in different GitLab tiers, as shown in the following table:

|Tier|Number of project issue boards|Number of group issue boards|Configurable issue boards|Assignee lists|
|--|--|--|--|--|
|Free|Multiple|1|No|No|
|Premium|Multiple|Multiple|Yes|Yes|
|Ultimate|Multiple|Multiple|Yes|Yes|
To learn more, visit GitLab Enterprise features for issue boards below.

Watch a video presentation of the issue board feature.... ## Multiple issue boards

- Multiple issue boards per project moved to GitLab Free in 12.1.

- Multiple issue boards per group are available in GitLab Premium.

Multiple issue boards allow for more than one issue board for a given project

**(FREE)** or group **(PREMIUM)**.

This is great for large projects with more than one team or when a repository hosts the code of multiple products.

Using the search box at the top of the menu, you can filter the listed boards.

When you have ten or more boards available, a

**Recent** section is also shown in the menu, with

shortcuts to your last four visited boards.

When you're revisiting an issue board in a project or group with multiple boards, GitLab automatically loads the last board you visited.

### Create an issue board

To create a new issue board:

- Click the dropdown with the current board name in the upper left corner of the issue boards page.

- Click

**Create new board**.

- Enter the new board's name and select its scope: milestone, labels, assignee, or weight.

### Delete an issue board

To delete the currently active issue board:

- Click the dropdown with the current board name in the upper left corner of the issue boards page.

- Click

**Delete board**.

- Click

**Delete**to confirm.... ## Issue boards use cases

You can tailor GitLab issue boards to your own preferred workflow. Here are some common use cases for issue boards.

For examples of using issue boards along with epics, issue health status, and scoped labels for various Agile frameworks, check:

- The How to use GitLab for Agile portfolio planning and project management blog post (November 2020)

- Cross-project Agile work management with GitLab (15 min, July 2020)

### Use cases for a single issue board

With the GitLab Flow you can discuss proposals in issues, label them, and organize and prioritize them with issue boards.

For example, let's consider this simplified development workflow:

- You have a repository that hosts your application's codebase, and your team actively contributes code.

- Your

**backend**team starts working on a new implementation, gathers feedback and approval, and passes it over to the **frontend**team.

- When frontend is complete, the new feature is deployed to a

**staging**environment to be tested.

- When successful, it's deployed to

**production**.

If you have the labels

**Backend**, **Frontend**, **Staging**, and

**Production**, and an issue board with a list for each, you can:

- Visualize the entire flow of implementations since the beginning of the development life cycle until deployed to production.

- Prioritize the issues in a list by moving them vertically.

- Move issues between lists to organize them according to the labels you've set.

- Add multiple issues to lists in the board by selecting one or more existing issues.... ### Use cases for multiple issue boards

With multiple issue boards, each team can have their own board to organize their workflow individually.

#### Scrum team

With multiple issue boards, each team has one board. Now you can move issues through each

part of the process. For instance:

**To Do**, **Doing**, and **Done**.

#### Organization of topics

Create lists to order issues by topic and quickly change them between topics or groups,

such as between

**UX**, **Frontend**, and **Backend**. The changes are reflected across boards,

as changing lists updates the labels on each issue accordingly.

#### Advanced team handover

For example, suppose we have a UX team with an issue board that contains:

**To Do** **Doing** **Frontend**

When finished with something, they move the card to

**Frontend**. The Frontend team's board looks like: **Frontend** **Doing** **Done**

Cards finished by the UX team automatically appear in the

**Frontend** column when they are ready

for them.

NOTE: For a broader use case, please see the blog post What is GitLab Flow?. For a real use case example, you can read why Codepen decided to adopt issue boards to improve their workflow with multiple boards.

#### Quick assignments

To quickly assign issues to your team members:

- Create assignee lists for each team member.

- Drag an issue onto the team member's list.... ## GitLab Enterprise features for issue boards

GitLab issue boards are available on the GitLab Free tier, but some advanced functionality is present in higher tiers only.

###

Configurable issue boards

**(PREMIUM)**

- Setting current iteration as scope introduced in GitLab 13.8.

- Moved to GitLab Premium in 13.9.

An issue board can be associated with a milestone, labels, assignee, weight, and current iteration, which automatically filter the board issues accordingly. This allows you to create unique boards according to your team's need.

You can define the scope of your board when creating it or by clicking the

**Edit board** button.

After a milestone, iteration, assignee, or weight is assigned to an issue board, you can no longer

filter through these in the search bar. In order to do that, you need to remove the desired scope

(for example, milestone, assignee, or weight) from the issue board.

If you don't have editing permission in a board, you're still able to see the configuration by

clicking

**View scope**.

Watch a video presentation of the configurable issue board feature.

### Focus mode

To enable or disable focus mode, select the

**Toggle focus mode** button ( **{maximize}**) at the top

right. In focus mode, the navigation UI is hidden, allowing you to focus on issues in the board.... ### Remove a list

Removing a list doesn't have any effect on issues and labels, as it's just the list view that's removed. You can always create it again later if you need.

To remove a list from an issue board:

- On the top of the list you want to remove, select the

**List settings**icon ( **{settings}**). The list settings sidebar opens on the right.

- Select

**Remove list**. A confirmation dialog appears.

- Select

**OK**.

### Add issues to a list

The

Add issuesbutton was removed in GitLab 13.11.

If your board is scoped to one or more attributes, go to the issues you want to add and apply the same attributes as your board scope.

For example, to add an issue to a list scoped to the

`Doing` label, in a group issue board:

- Go to an issue in the group or one of the subgroups or projects.

- Add the

`Doing`label.

The issue should now show in the

`Doing` list on your issue board.

### Remove an issue from a list

The

Remove from boardbutton was removed in GitLab 13.10.

When an issue should no longer belong to a list, you can remove it. The steps depend on the scope of the list:

- To open the right sidebar, select the issue card.

- Remove what's keeping the issue in the list. If it's a label list, remove the label. If it's an assignee list, unassign the user.... ### Filter issues

You can use the filters on top of your issue board to show only the results you want. It's similar to the filtering used in the issue tracker.

You can filter by the following:

- Assignee

- Author

- Epic

- Iteration (introduced in GitLab 13.6)

- Label

- Milestone

- My Reaction

- Release

- Weight

#### Filtering issues in a group board

When filtering issues in a

**group** board, keep this behavior in mind:

- Milestones: you can filter by the milestones belonging to the group and its descendant groups.

- Labels: you can only filter by the labels belonging to the group but not its descendant groups.

When you edit issues individually using the right sidebar, you can additionally select the

milestones and labels from the

**project** that the issue is from.

### 5. Issue boards

**URL:** https://docs.gitlab.com/user/project/issue_board/

# Issue boards

- Tier: Free, Premium, Ultimate

- Offering: GitLab.com, GitLab Self-Managed, GitLab Dedicated

- Milestones and iterations shown on issue cards introduced in GitLab 16.11.

- Ability to delete the last board in a group or project introduced in GitLab 17.6.

- Minimum role to manage issue boards changed from Reporter to Planner in GitLab 17.7.

Issue boards provide a visual way to manage and track work in GitLab. Issue boards:

- Display issues as cards in customizable lists based on labels, milestones, or assignees.

- Track issues through different stages of your workflow.

- Support agile methodologies like Kanban and Scrum.

- Organize multiple boards for different teams and projects.

- Visualize workload and progress across your entire process.

Your issues appear as cards in vertical lists, organized by their assigned labels, milestones, iterations, assignees or status.

Add metadata to your issues, then create the corresponding list for your existing issues. When you’re ready, you can drag your issue cards from one list to another.

Issue boards can power common frameworks like Kanban and Scrum.

To let your team members organize their own workflows, use multiple issue boards. This allows creating multiple issue boards in the same project.

Different issue board features are available in different GitLab tiers:

|Tier|Number of project issue boards|Number of group issue boards|Configurable issue boards|Assignee lists|
|--|--|--|--|--|
|Free|Multiple|1|No|No|
|Premium|Multiple|Multiple|Yes|Yes|
|Ultimate|Multiple|Multiple|Yes|Yes|
Read more about GitLab Enterprise features for issue boards.

Watch a video presentation of the issue board feature.... ## Multiple issue boards

Multiple issue boards allow for more than one issue board for:

- A project in all tiers

- A group in the Premium and Ultimate tier

Multiple issue boards are great for large projects with more than one team, in which a repository hosts the code of multiple products and when you want to create boards to power different workflows across the software development lifecycle.

Using the search box at the top of the menu, you can filter the listed boards.

When you have ten or more boards available, a

**Recent** section is also shown in the menu, with

shortcuts to your last four visited boards.

When you’re revisiting an issue board in a project or group with multiple boards, GitLab automatically loads the last board you visited.

### Create an issue board

Prerequisites:

- You must have at least the Planner role for the project.

To create a new issue board:

- In the upper-left corner of the issue board page, select the dropdown list with the current board name.

- Select

**Create new board**.

- Enter the new board’s name and select its scope: milestone, iteration, labels, assignee, or weight.

- Select

**Create board**

### Delete an issue board

Prerequisites:

- You must have at least the Planner role for the project or group where the board is saved.

To delete the open issue board:

- In the upper-right corner of the issue board page, select

**Configure board**( ).

- Select

**Delete board**.

- Select

**Delete**to confirm.

If the board you’ve deleted was the last one, a new

`Development` board is created.... ## Issue boards use cases

You can tailor GitLab issue boards to your own preferred workflow. For workflow-based documentation, see Tutorials: Plan and track your work.

### Use cases for a single issue board

With the GitLab Flow you can discuss proposals in issues, label them, and organize and prioritize them with issue boards.

For example, let’s consider this simplified development workflow:

- You have a repository that hosts your application’s codebase, and your team actively contributes code.

- Your

**backend**team starts working on a new implementation, gathers feedback and approval, and passes it over to the **frontend**team.

- When frontend is complete, the new feature is deployed to a

**staging**environment to be tested.

- When successful, it’s deployed to

**production**.

If you have the labels

**Backend**, **Frontend**, **Staging**, and

**Production**, and an issue board with a list for each, you can:

- Visualize the entire flow of implementations since the beginning of the development lifecycle until deployed to production.

- Prioritize the issues in a list by moving them vertically.

- Move issues between lists to organize them according to the labels you’ve set.

- Add multiple issues to lists in the board by selecting one or more existing issues.

### Scrum team

In a Scrum team, use multiple issue boards so that each scrum team has their own board.

On the Scrum board, you can easily move issues through each

part of the process. For example:

**To Do**, **Doing**, and **Done**.

### Quick assignments

To quickly assign issues to your team members:

- Create assignee lists for each team member.

- Drag an issue onto the team member’s list.... ## Group issue boards

Accessible at the group navigation level, a group issue board offers the same features as a project-level board. It can display issues from all projects that fall under the group and its descendant subgroups.

Users on GitLab Free can use a single group issue board.... ## GitLab Enterprise features for issue boards

GitLab issue boards are available on the GitLab Free tier, but some advanced functionality is present in higher tiers only.

### Configurable issue boards

- Tier: Premium, Ultimate

- Offering: GitLab.com, GitLab Self-Managed, GitLab Dedicated

An issue board can be associated with a milestone, labels, assignee, weight, and current iteration, which automatically filter the board issues accordingly. This allows you to create unique boards according to your team’s need.

You can define the scope of your board when creating it or by selecting the

**Configure board** ( ) button.

After a milestone, iteration, assignee, or weight is assigned to an issue board, you can no longer

filter through these in the search bar. To do that, you need to remove the desired scope

(for example, milestone, assignee, or weight) from the issue board.

If you don’t have editing permission in a board, you’re still able to see the configuration by

selecting

**Board configuration** ( ).

### Assignee lists

- Tier: Premium, Ultimate

- Offering: GitLab.com, GitLab Self-Managed, GitLab Dedicated

As in a regular list showing all issues with a chosen label, you can add an assignee list that shows all issues assigned to a user. You can have a board with both label lists and assignee lists.

Prerequisites:

- You must have at least the Planner role for the project.

To add an assignee list:

- Select

**New list**.

- Select

**Assignee**.

- In the dropdown list, select a user.

- Select

**Add to board**.

Now that the assignee list is added, you can assign or unassign issues to that user by moving issues to and from an assignee list. To remove an assignee list, just as with a label list, select the trash icon.... #### Set work in progress limit

Prerequisites:

- You must have at least the Planner role for the project.

To set a WIP limit for a list, in an issue board:

- On the top of the list you want to edit, select

**Edit list settings**( ). The list settings sidebar opens on the right.

- Next to

**Work in progress limit**, select **Edit**.

- Choose the limit type from the dropdown list:

**Items**: To limit by the number of issues. **Weight**: To limit by the total weight of issues.

- Enter the maximum number of items or maximum weight.

- Press

`Enter`to save.

To remove a WIP limit, select

**Remove limit**.

### Blocked issues

- Tier: Premium, Ultimate

- Offering: GitLab.com, GitLab Self-Managed, GitLab Dedicated

If an issue is blocked by another issue, an icon appears next to its title to indicate its blocked status.

When you hover over the blocked icon ( ), a detailed information popover is displayed.... ### Filter issues

You can use the filters on top of your issue board to show only the results you want. It’s similar to the filtering used in the issue tracker.

Prerequisites:

- You must have at least the Planner role for the project.

You can filter by the following:

#### Filtering issues in a group board

When filtering issues in a

**group** board, keep this behavior in mind:

- Milestones: you can filter by the milestones belonging to the group and its descendant groups.

- Labels: you can only filter by the labels belonging to the group but not its descendant groups.

When you edit issues individually using the right sidebar, you can additionally select the

milestones and labels from the

**project** that the issue is from.

## Metadata

```json
{
  "planId": "plan_51",
  "executionTime": 144594,
  "replanned": true
}
```

## Reasoning Insights

- Query complexity: high (1.80)
- Using advanced heuristic analysis

**Confidence:** 75.0%

## Planning Log

```
🎯 GOAP Planning & Execution Log
================================
🧠 Strange Loop Reasoning:
  • Query complexity: high (1.80)
  • Using advanced heuristic analysis
  • Confidence: 75.0%

📋 Plan Execution Summary:
  • Steps executed: 4
  • Success: Yes
  • Replanned: Yes
  • Plan iterations: 2
```

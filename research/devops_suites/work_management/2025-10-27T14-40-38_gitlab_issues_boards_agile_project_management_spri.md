# Search Results

**Query:** GitLab Issues Boards agile project management sprint planning backlog capabilities features 2024 2025
**Date:** 2025-10-27T14:40:38.722Z

## Answer

# GitLab Issue Boards for Agile Project Management: Comprehensive Sprint Planning and Backlog Capabilities

GitLab Issue Boards provide a robust visual framework for agile project management, enabling teams to plan sprints, manage backlogs, and execute workflows through an integrated platform that combines issue tracking with project management capabilities.

## Core Issue Board Functionality

GitLab Issue Boards serve as a software project management tool designed to plan, organize, and visualize workflows for feature or product releases[1]. The boards display issues as cards in customizable lists based on labels, milestones, or assignees, supporting both Kanban and Scrum methodologies[1]. This visual approach eliminates the need to switch between platforms, as everything remains centralized within GitLab's ecosystem[4].

The fundamental architecture allows teams to **organize multiple boards** for different teams and projects, visualize workload and progress across entire processes, and track issues through different workflow stages[1]. Issues appear as cards in vertical lists, with metadata that can be added and updated, enabling drag-and-drop functionality to move cards between workflow stages[4].

## Sprint Planning Capabilities

### Milestone and Iteration Management

GitLab implements sprint planning through **Milestones and Iterations**, which serve as time-boxed containers for sprint work[2]. Teams define sprints by creating milestones with specific start and end dates, establishing a predictable rhythm for development cycles[3]. The milestone feature allows teams to associate issues and merge requests with specific sprints, making it straightforward to plan and track progress across releases[1].

For recurring sprint cycles, **Iterations** provide enhanced capabilities specifically designed for agile teams[2]. Iterations behave like sprints and can repeat on a cadence, whereas milestones serve as general time goals attached to issues[3]. Teams can assign issues to iterations during sprint planning, with the iteration feature providing better visibility and control over agile planning and delivery[2].

### Sprint Planning Workflow

The sprint planning process in GitLab follows a structured approach that can be executed both synchronously and asynchronously[2]. During **synchronous planning**, teams pull up the Backlog board and work through each story, reviewing acceptance criteria, breaking down stories into tasks, estimating story point effort using the **Weight** field, and applying status labels like `status::ready` to indicate sprint-ready items[2].

For **asynchronous planning**, teams create a sprint planning issue where discussion threads are opened for each story assigned to the upcoming sprint[2]. Team members collaborate by discussing acceptance criteria, voting on story points using reaction emojis, and breaking down vertical slices into implementation steps[2]. This approach provides flexibility for distributed teams while maintaining thorough planning rigor.

## Backlog Management Features

### Backlog Organization and Prioritization

GitLab's Issue Boards serve as the **Product Backlog**, where product owners create and prioritize user stories to reflect business and customer needs[2]. The board organized with iterations as lists offers a drag-and-drop workflow experience that allows effortless prioritization of the backlog and assignment of stories to upcoming sprints[2].

The backlog can be refined using multiple organizational methods. Teams can **create lists based on labels** to represent different workflow stages, such as "Backend," "Frontend," "Staging," and "Production". This structure enables visualization of the entire flow of implementations from development lifecycle inception through production deployment. Issues can be prioritized within lists by moving them vertically, and moved between lists to organize them according to assigned labels.

### Label-Based Workflow Management

Labels play a crucial role in backlog management within GitLab[8]. **Project labels** can be assigned to issues and merge requests within that project only, while **Group labels** can be assigned across any project in the selected group or its subgroups[8]. Teams use labels to categorize issues using colors and descriptive titles like "bug," "feature request," or "docs," dynamically filter and manage issues, and search through issue lists and boards[8].

**Label Priority** provides an additional dimension for backlog refinement[8]. Teams can star labels to indicate priority and drag starred labels to change their relative priority, with higher positions indicating higher priority[8]. When sorting by Label Priority, GitLab prioritizes items with higher priority labels, followed by items without prioritized labels[8].

## Advanced Features for Sprint Execution

### Configurable Issue Boards

In **Premium and Ultimate tiers**, GitLab offers configurable issue boards that can be associated with milestones, labels, assignees, weights, and current iterations[1]. This automatically filters board issues according to these parameters, allowing teams to create unique boards tailored to their specific needs. Teams can define board scope during creation or by selecting the "Configure board" or "Edit board" button.

The configuration capability enables teams to set up specialized views for different purposes. For example, a team might create a board filtered by the current sprint milestone and specific team labels, providing a focused view of sprint work without extraneous noise[3].

### Assignee and Milestone Lists

**Assignee lists** (available in Premium and Ultimate tiers) allow teams to create lists showing all issues assigned to specific users[1]. This feature enables quick workload visualization and facilitates moving issues to and from assignee lists to manage assignments dynamically[1]. Teams can organize boards by assignee or by squad using scoped labels, supporting workflows across the software development lifecycle[2].

**Milestone lists** provide another dimension of organization, filtering issues by assigned milestone and offering additional freedom and visibility on issue boards. Teams can drag issues to and from milestone lists to manipulate the milestone assignment of issues.

### Real-Time Tracking and Reporting

GitLab provides **Burndown Charts** that allow teams to track scoped work "burning down" as items are completed in a sprint[2]. This real-time visibility enables teams to react to risks sooner and adapt accordingly, such as informing stakeholders about potential delays to future sprints[2]. The burndown chart visualization helps teams maintain sprint momentum and make data-driven decisions during execution.

The platform also offers **velocity tracking** capabilities, where teams can monitor how many story points or tasks are completed in each sprint[3]. The total number of story points (weight) allocated to each sprint appears at the top of each iteration list, helping teams incorporate velocity into sprint commitments[2].

## Multi-Board and Multi-Team Support

### Multiple Issue Boards

GitLab supports **multiple issue boards** at both project and group levels, with availability varying by tier[1]. Free tier provides multiple project boards and one group board, while Premium and Ultimate tiers offer multiple boards for both projects and groups[1]. This capability is particularly valuable for large projects with multiple teams or repositories hosting code for multiple products.

When ten or more boards are available, GitLab displays a "Recent" section in the board menu with shortcuts to the last four visited boards[1]. The platform automatically loads the last visited board when returning to a project or group with multiple boards[1].

### Use Cases for Multiple Boards

**Scrum teams** can leverage multiple boards so each team maintains their own board for workflow organization[1]. Issues can be moved through process stages such as "To Do," "Doing," and "Done," with each team maintaining visibility into their specific sprint execution[1].

**Advanced team handoff** scenarios benefit from multiple boards as well[4]. For instance, a UX team might have a board with "To Do," "Doing," and "Frontend" columns[4]. When UX work is complete, cards move to "Frontend," automatically appearing in the Frontend team's board in their "Frontend" column, facilitating seamless cross-team collaboration[4].

## Integration with Development Workflow

### Issue-to-Code Traceability

GitLab's unified platform provides **end-to-end traceability** from planning to deployment[3]. Issues can be linked to merge requests, with closing keywords automatically updating issue status when code is merged[3]. This integration means teams can move from an executive dashboard to a roadmap, to an epic, to a user story, to a merge request, and finally to the deployment that shipped the change—all within a single system[3].

The **Issue Weight** attribute serves as the estimation mechanism, indicating the estimated effort for user stories[2]. During sprint planning meetings, teams assign weights to issues to reflect technical effort, providing the foundation for capacity planning and velocity tracking[2].

### Task Breakdown and Collaboration

GitLab **Tasks** enable teams to break down user stories into discrete pieces of work[2]. Tasks are equipped with the same metadata as issues, including assignee, iteration, weight, labels, time tracking, and collaboration features[2]. This comprehensive feature set allows agile teams and project managers to manage workloads effectively, prioritize tasks, and ensure seamless collaboration among developers[2].

**Discussion threads** within issues facilitate collaboration directly on work items[2]. Team members can comment, attach files, and provide real-time updates, ensuring clear communication throughout the sprint without requiring external collaboration tools[2].

##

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

Now that the assignee list is added, you can assign or unassign issues to that user by moving issues to and from an assignee list. To remove an assignee list, just as with a label list, select the trash icon.... ## Actions you can take on an issue board

- Edit an issue.

- Create a new list.

- Remove an existing list.

- Remove an issue from a list.

- Filter issues that appear across your issue board.

- Move issues and lists.

- Drag and reorder the lists.

- Change issue labels (by dragging an issue between lists).

- Close an issue (by dragging it to the

**Closed**list).

### Edit an issue

You can edit an issue without leaving the board view. To open the right sidebar, select an issue card (not its title).

Prerequisites:

- You must have at least the Planner role for the project.

You can edit the following issue attributes in the right sidebar:

- Assignees

- Confidentiality

- Due date

- Epic

- Health status

- Iteration

- Labels

- Milestone

- Notifications setting

- Title

- Weight

- Time tracking

If your administrator enabled the issue drawer, when you select an issue card from the issue board, the issue opens in a drawer. There, you can edit all the fields, including the description, comments, or related items.

### Create a new list

- Creating a list between existing lists introduced in GitLab 17.5.

You can create a new list between two existing lists or at the right of an issue board.

To create a new list between two lists:

On the left sidebar, select

**Search or go to**and find your project.

Select

**Plan**> **Issue boards**.

Hover or move keyboard focus between two lists.

Select

**New list**. The new list panel opens.

Choose the label, user, milestone, iteration, or status to base the new list on.

Select

**Add to board**.

The new list is inserted in the same position on the board as the new list panel.

To move and reorder lists, drag them around.

Alternatively, you can select the

**New list** at the right end of the board.

The new list is inserted at the right end of the lists, before **Closed**.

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

Now that the assignee list is added, you can assign or unassign issues to that user by moving issues to and from an assignee list. To remove an assignee list, just as with a label list, select the trash icon.... ## Actions you can take on an issue board

- Edit an issue.

- Create a new list.

- Remove an existing list.

- Remove an issue from a list.

- Filter issues that appear across your issue board.

- Move issues and lists.

- Drag and reorder the lists.

- Change issue labels (by dragging an issue between lists).

- Close an issue (by dragging it to the

**Closed**list).

### Edit an issue

You can edit an issue without leaving the board view. To open the right sidebar, select an issue card (not its title).

Prerequisites:

- You must have at least the Planner role for the project.

You can edit the following issue attributes in the right sidebar:

- Assignees

- Confidentiality

- Due date

- Epic

- Health status

- Iteration

- Labels

- Milestone

- Notifications setting

- Title

- Weight

- Time tracking

If your administrator enabled the issue drawer, when you select an issue card from the issue board, the issue opens in a drawer. There, you can edit all the fields, including the description, comments, or related items.

### Create a new list

- Creating a list between existing lists introduced in GitLab 17.5.

You can create a new list between two existing lists or at the right of an issue board.

To create a new list between two lists:

On the left sidebar, select

**Search or go to**and find your project.

Select

**Plan**> **Issue boards**.

Hover or move keyboard focus between two lists.

Select

**New list**. The new list panel opens.

Choose the label, user, milestone, iteration, or status to base the new list on.

Select

**Add to board**.

The new list is inserted in the same position on the board as the new list panel.

To move and reorder lists, drag them around.

Alternatively, you can select the

**New list** at the right end of the board.

The new list is inserted at the right end of the lists, before **Closed**.

### 3. Issue board · Project · User · Help · GitLab

**URL:** https://ewserver.di.unimi.it/gitlab/help/user/project/issue_board.md

# Issue Boards

## Overview

The GitLab Issue Board is a software project management tool used to plan, organize, and visualize a workflow for a feature or product release. It can be used as a Kanban or a Scrum board.

It provides perfect pairing between issue tracking and project management, keeping everything in the same place, so that you don't need to jump between different platforms to organize your workflow.

With GitLab Issue Boards, you organize your issues in lists that correspond to their assigned labels, visualizing issues designed as cards throughout that lists.

You define your process and GitLab organizes it for you. You add your labels then create the corresponding list to pull in your existing issues. When you're ready, you can drag and drop your issue cards from one step to the next.

**

Watch a video presentation of

Issue Boards** (version introduced in GitLab 8.11 - August 2016).

### Advanced features of Issue Boards

With GitLab Starter, you can create

multiple issue boards for a given project.

**[STARTER]**

With GitLab Premium, you can also create multiple

issue boards for your groups, and add lists for assignees and

milestones.

**[PREMIUM]**

Check all the advanced features of Issue Boards below.... ## How it works

The Issue Board builds on GitLab's existing issue tracking functionality and leverages the power of labels by utilizing them as lists of the scrum board.

With the Issue Board you can have a different view of your issues while maintaining the same filtering and sorting abilities you see across the issue tracker. An Issue Board is based on its project's label structure, therefore, it applies the same descriptive labels to indicate placement on the board, keeping consistency throughout the entire development lifecycle.

An Issue Board shows you what issues your team is working on, who is assigned to each, and where in the workflow those issues are.

You create issues, host code, perform reviews, build, test,

and deploy from one single platform. Issue Boards help you to visualize

and manage the entire process

*in* GitLab.

With Multiple Issue Boards, available only in different tiers of GitLab Enterprise Edition, you go even further, as you can not only keep yourself and your project organized from a broader perspective with one Issue Board per project, but also allow your team members to organize their own workflow by creating multiple Issue Boards within the same project.... ## Use cases

There are many ways to use GitLab Issue Boards tailored to your own preferred workflow. Here are some common use cases for Issue Boards.

### Use cases for a single Issue Board

GitLab Workflow allows you to discuss proposals in issues, categorize them with labels, and from there organize and prioritize them with Issue Boards.

For example, let's consider this simplified development workflow:

- You have a repository hosting your app's codebase and your team actively contributing to code

- Your

**backend**team starts working a new implementation, gathers feedback and approval, and pass it over to **frontend**

- When frontend is complete, the new feature is deployed to

**staging**to be tested

- When successful, it is deployed to

**production**

If we have the labels "

**backend**", " **frontend**", " **staging**", and

" **production**", and an Issue Board with a list for each, we can:

- Visualize the entire flow of implementations since the beginning of the development lifecycle until deployed to production

- Prioritize the issues in a list by moving them vertically

- Move issues between lists to organize them according to the labels you've set

- Add multiple issues to lists in the board by selecting one or more existing issues... ### Use cases for Multiple Issue Boards

With Multiple Issue Boards, available only in GitLab Enterprise Edition, each team can have their own board to organize their workflow individually.

#### Scrum team

With Multiple Issue Boards, each team has one board. Now you can move issues through each

part of the process. For instance:

**To Do**, **Doing**, and **Done**.

#### Organization of topics

Create lists to order things by topic and quickly change them between topics or groups,

such as between

**UX**, **Frontend**, and **Backend**. The changes will be reflected across boards,

as changing lists will update the label accordingly.

#### Advanced team handover

For example, suppose we have a UX team with an Issue Board that contains:

**To Do** **Doing** **Frontend**

When done with something, they move the card to

**Frontend**. The Frontend team's board looks like: **Frontend** **Doing** **Done**

Cards finished by the UX team will automatically appear in the

**Frontend** column when they're ready for them.

NOTE:

**Note:**

For a broader use case, please see the blog post

GitLab Workflow, an Overview.

For a real use case example, you can read why

Codepen decided to adopt Issue Boards

to improve their workflow with multiple boards.

#### Quick assignments

Create lists for each of your team members and quickly drag-and-drop issues onto each team member.... ## Permissions

Developers and up can use all the functionality of the Issue Board, that is, create or delete lists and drag issues from one list to another.... ## GitLab Enterprise features for Issue Boards

GitLab Issue Boards are available on GitLab Core and GitLab.com Free, but some advanced functionalities are only present in higher tiers: GitLab.com Bronze, Silver, or Gold, or GitLab self-managed Starter, Premium, and Ultimate, as described on the following sections.

For a collection of features per tier, check the summary below.

###

Multiple Issue Boards

**[STARTER]**

Introduced in GitLab Enterprise Edition 8.13.

Multiple Issue Boards, as the name suggests, allow for more than one Issue Board for a given project or group. This is great for large projects with more than one team or in situations where a repository is used to host the code of multiple products.

Clicking on the current board name in the upper left corner will reveal a menu from where you can create another Issue Board or delete the existing one. Using the search box at the top of the menu, you can filter the listed boards.

When you have 10 or more boards available, a "Recent" section is also shown in the menu. These are shortcuts to your last 4 visited boards.

When you're revisiting an issue board in a project or group with multiple boards, GitLab will automatically load the last board you visited.

NOTE:

**Note:**

The Multiple Issue Boards feature is available for

**projects in GitLab Starter Edition** and for **groups in GitLab Premium Edition**.... ###

Configurable Issue Boards

**[STARTER]**

Introduced in GitLab Starter Edition 10.2.

An Issue Board can be associated with a GitLab Milestone, Labels, Assignee and Weight which will automatically filter the Board issues according to these fields. This allows you to create unique boards according to your team's need.

You can define the scope of your board when creating it or by clicking on the "Edit board" button. Once a milestone, assignee or weight is assigned to an Issue Board, you will no longer be able to filter through these in the search bar. In order to do that, you need to remove the desired scope (e.g. milestone, assignee or weight) from the Issue Board.

If you don't have editing permission in a board, you're still able to see the configuration by clicking on "View scope".

###

Focus mode

**[STARTER]**

Introduced in GitLab Starter 9.1.

Click the button at the top right to toggle focus mode on and off. In focus mode, the navigation UI is hidden, allowing you to focus on issues in the board.

###

Sum of Issue Weights

**[STARTER]**

The top of each list indicates the sum of issue weights for the issues that belong to that list. This is useful when using boards for capacity allocation, especially in combination with assignee lists.... ###

Milestone lists

**[PREMIUM]**

Introduced in GitLab 11.2 Premium.

As of 11.2, you're also able to create lists of a milestone. As the name states, these are lists that filter issues by the assigned milestone, giving you more freedom and visibility on the Issue Board. To do so:

- Click

**Add list**.

- Select the

**Milestone**tab.

- Search and click on the milestone.

Similar to the assignee lists, you're now able to drag issues to and/or from a milestone list to manipulate the milestone of the dragged issues. As on another list types, click on the trash icon to remove it.

### Summary of features per tier

Different issue board features are available in different GitLab tiers, as shown in the following table:

|Tier|Number of Project Issue Boards|Number of Group Issue Boards|Configurable Issue Boards|Assignee Lists|
|--|--|--|--|--|
|Core / Free|1|1|No|No|
|Starter / Bronze|Multiple|1|Yes|No|
|Premium / Silver|Multiple|Multiple|Yes|Yes|
|Ultimate / Gold|Multiple|Multiple|Yes|Yes|

### 4. Issue boards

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

Now that the assignee list is added, you can assign or unassign issues to that user by moving issues to and from an assignee list. To remove an assignee list, just as with a label list, select the trash icon.... ## Actions you can take on an issue board

- Edit an issue.

- Create a new list.

- Remove an existing list.

- Remove an issue from a list.

- Filter issues that appear across your issue board.

- Move issues and lists.

- Drag and reorder the lists.

- Change issue labels (by dragging an issue between lists).

- Close an issue (by dragging it to the

**Closed**list).

### Edit an issue

You can edit an issue without leaving the board view. To open the right sidebar, select an issue card (not its title).

Prerequisites:

- You must have at least the Planner role for the project.

You can edit the following issue attributes in the right sidebar:

- Assignees

- Confidentiality

- Due date

- Epic

- Health status

- Iteration

- Labels

- Milestone

- Notifications setting

- Title

- Weight

- Time tracking

If your administrator enabled the issue drawer, when you select an issue card from the issue board, the issue opens in a drawer. There, you can edit all the fields, including the description, comments, or related items.

### Create a new list

- Creating a list between existing lists introduced in GitLab 17.5.

You can create a new list between two existing lists or at the right of an issue board.

To create a new list between two lists:

On the left sidebar, select

**Search or go to**and find your project.

Select

**Plan**> **Issue boards**.

Hover or move keyboard focus between two lists.

Select

**New list**. The new list panel opens.

Choose the label, user, milestone, iteration, or status to base the new list on.

Select

**Add to board**.

The new list is inserted in the same position on the board as the new list panel.

To move and reorder lists, drag them around.

Alternatively, you can select the

**New list** at the right end of the board.

The new list is inserted at the right end of the lists, before **Closed**.

### 5. Issue board · Project · User · Help · GitLab

**URL:** https://ewserver.di.unimi.it/gitlab/help/user/project/issue_board.md

# Issue Boards

## Overview

The GitLab Issue Board is a software project management tool used to plan, organize, and visualize a workflow for a feature or product release. It can be used as a Kanban or a Scrum board.

It provides perfect pairing between issue tracking and project management, keeping everything in the same place, so that you don't need to jump between different platforms to organize your workflow.

With GitLab Issue Boards, you organize your issues in lists that correspond to their assigned labels, visualizing issues designed as cards throughout that lists.

You define your process and GitLab organizes it for you. You add your labels then create the corresponding list to pull in your existing issues. When you're ready, you can drag and drop your issue cards from one step to the next.

**

Watch a video presentation of

Issue Boards** (version introduced in GitLab 8.11 - August 2016).

### Advanced features of Issue Boards

With GitLab Starter, you can create

multiple issue boards for a given project.

**[STARTER]**

With GitLab Premium, you can also create multiple

issue boards for your groups, and add lists for assignees and

milestones.

**[PREMIUM]**

Check all the advanced features of Issue Boards below.... ## How it works

The Issue Board builds on GitLab's existing issue tracking functionality and leverages the power of labels by utilizing them as lists of the scrum board.

With the Issue Board you can have a different view of your issues while maintaining the same filtering and sorting abilities you see across the issue tracker. An Issue Board is based on its project's label structure, therefore, it applies the same descriptive labels to indicate placement on the board, keeping consistency throughout the entire development lifecycle.

An Issue Board shows you what issues your team is working on, who is assigned to each, and where in the workflow those issues are.

You create issues, host code, perform reviews, build, test,

and deploy from one single platform. Issue Boards help you to visualize

and manage the entire process

*in* GitLab.

With Multiple Issue Boards, available only in different tiers of GitLab Enterprise Edition, you go even further, as you can not only keep yourself and your project organized from a broader perspective with one Issue Board per project, but also allow your team members to organize their own workflow by creating multiple Issue Boards within the same project.... ## Use cases

There are many ways to use GitLab Issue Boards tailored to your own preferred workflow. Here are some common use cases for Issue Boards.

### Use cases for a single Issue Board

GitLab Workflow allows you to discuss proposals in issues, categorize them with labels, and from there organize and prioritize them with Issue Boards.

For example, let's consider this simplified development workflow:

- You have a repository hosting your app's codebase and your team actively contributing to code

- Your

**backend**team starts working a new implementation, gathers feedback and approval, and pass it over to **frontend**

- When frontend is complete, the new feature is deployed to

**staging**to be tested

- When successful, it is deployed to

**production**

If we have the labels "

**backend**", " **frontend**", " **staging**", and

" **production**", and an Issue Board with a list for each, we can:

- Visualize the entire flow of implementations since the beginning of the development lifecycle until deployed to production

- Prioritize the issues in a list by moving them vertically

- Move issues between lists to organize them according to the labels you've set

- Add multiple issues to lists in the board by selecting one or more existing issues... ### Use cases for Multiple Issue Boards

With Multiple Issue Boards, available only in GitLab Enterprise Edition, each team can have their own board to organize their workflow individually.

#### Scrum team

With Multiple Issue Boards, each team has one board. Now you can move issues through each

part of the process. For instance:

**To Do**, **Doing**, and **Done**.

#### Organization of topics

Create lists to order things by topic and quickly change them between topics or groups,

such as between

**UX**, **Frontend**, and **Backend**. The changes will be reflected across boards,

as changing lists will update the label accordingly.

#### Advanced team handover

For example, suppose we have a UX team with an Issue Board that contains:

**To Do** **Doing** **Frontend**

When done with something, they move the card to

**Frontend**. The Frontend team's board looks like: **Frontend** **Doing** **Done**

Cards finished by the UX team will automatically appear in the

**Frontend** column when they're ready for them.

NOTE:

**Note:**

For a broader use case, please see the blog post

GitLab Workflow, an Overview.

For a real use case example, you can read why

Codepen decided to adopt Issue Boards

to improve their workflow with multiple boards.

#### Quick assignments

Create lists for each of your team members and quickly drag-and-drop issues onto each team member.... ## Permissions

Developers and up can use all the functionality of the Issue Board, that is, create or delete lists and drag issues from one list to another.... ## GitLab Enterprise features for Issue Boards

GitLab Issue Boards are available on GitLab Core and GitLab.com Free, but some advanced functionalities are only present in higher tiers: GitLab.com Bronze, Silver, or Gold, or GitLab self-managed Starter, Premium, and Ultimate, as described on the following sections.

For a collection of features per tier, check the summary below.

###

Multiple Issue Boards

**[STARTER]**

Introduced in GitLab Enterprise Edition 8.13.

Multiple Issue Boards, as the name suggests, allow for more than one Issue Board for a given project or group. This is great for large projects with more than one team or in situations where a repository is used to host the code of multiple products.

Clicking on the current board name in the upper left corner will reveal a menu from where you can create another Issue Board or delete the existing one. Using the search box at the top of the menu, you can filter the listed boards.

When you have 10 or more boards available, a "Recent" section is also shown in the menu. These are shortcuts to your last 4 visited boards.

When you're revisiting an issue board in a project or group with multiple boards, GitLab will automatically load the last board you visited.

NOTE:

**Note:**

The Multiple Issue Boards feature is available for

**projects in GitLab Starter Edition** and for **groups in GitLab Premium Edition**.... ###

Configurable Issue Boards

**[STARTER]**

Introduced in GitLab Starter Edition 10.2.

An Issue Board can be associated with a GitLab Milestone, Labels, Assignee and Weight which will automatically filter the Board issues according to these fields. This allows you to create unique boards according to your team's need.

You can define the scope of your board when creating it or by clicking on the "Edit board" button. Once a milestone, assignee or weight is assigned to an Issue Board, you will no longer be able to filter through these in the search bar. In order to do that, you need to remove the desired scope (e.g. milestone, assignee or weight) from the Issue Board.

If you don't have editing permission in a board, you're still able to see the configuration by clicking on "View scope".

###

Focus mode

**[STARTER]**

Introduced in GitLab Starter 9.1.

Click the button at the top right to toggle focus mode on and off. In focus mode, the navigation UI is hidden, allowing you to focus on issues in the board.

###

Sum of Issue Weights

**[STARTER]**

The top of each list indicates the sum of issue weights for the issues that belong to that list. This is useful when using boards for capacity allocation, especially in combination with assignee lists.... ###

Milestone lists

**[PREMIUM]**

Introduced in GitLab 11.2 Premium.

As of 11.2, you're also able to create lists of a milestone. As the name states, these are lists that filter issues by the assigned milestone, giving you more freedom and visibility on the Issue Board. To do so:

- Click

**Add list**.

- Select the

**Milestone**tab.

- Search and click on the milestone.

Similar to the assignee lists, you're now able to drag issues to and/or from a milestone list to manipulate the milestone of the dragged issues. As on another list types, click on the trash icon to remove it.

### Summary of features per tier

Different issue board features are available in different GitLab tiers, as shown in the following table:

|Tier|Number of Project Issue Boards|Number of Group Issue Boards|Configurable Issue Boards|Assignee Lists|
|--|--|--|--|--|
|Core / Free|1|1|No|No|
|Starter / Bronze|Multiple|1|Yes|No|
|Premium / Silver|Multiple|Multiple|Yes|Yes|
|Ultimate / Gold|Multiple|Multiple|Yes|Yes|

## Metadata

```json
{
  "planId": "plan_50",
  "executionTime": 93890,
  "replanned": false
}
```

## Reasoning Insights

- Query complexity: high (1.80)
- Detected domains: recent
- Temporal focus: specific timeframe
- Using advanced heuristic analysis

**Confidence:** 85.0%

## Planning Log

```
🎯 GOAP Planning & Execution Log
================================
🧠 Strange Loop Reasoning:
  • Query complexity: high (1.80)
  • Detected domains: recent
  • Temporal focus: specific timeframe
  • Using advanced heuristic analysis
  • Confidence: 85.0%

📋 Plan Execution Summary:
  • Steps executed: 4
  • Success: Yes
  • Replanned: No
```

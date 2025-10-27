# Search Results

**Query:** GitHub Projects Issues work management sprint planning Kanban board capabilities limitations 2024 2025
**Date:** 2025-10-27T14:38:47.738Z

## Answer

GitHub Projects (2024–2025) offers robust **Kanban board capabilities** for work management, sprint planning, and issue tracking, with significant improvements in flexibility, automation, and integration. However, there are still notable **limitations** compared to specialized agile tools.

---

## Core Capabilities

**1. Native Kanban Boards**
- **Customizable columns:** You can create and name columns (e.g., To Do, In Progress, Review, Done) to match your workflow[3][6][8].
- **Drag-and-drop:** Issues, pull requests, and draft issues can be moved between columns, updating their status automatically[3][8].
- **Multiple views:** Switch between Kanban board, table, and roadmap views for different planning perspectives[2][6][7].

**2. Work Management & Sprint Planning**
- **Custom fields:** Track metadata such as priority, story points, dates, and iterations (sprints) using custom fields[1][6].
- **Iteration support:** Configure iterations with flexible date ranges to represent sprints or cycles, and group/filter issues by iteration[1][9].
- **Milestones:** Use milestones to group issues for a sprint or release, though this is less sophisticated than dedicated sprint management tools[3][7].
- **Templates:** Save and reuse project templates for sprints, backlogs, or releases[1].

**3. Automation & Integration**
- **Automated workflows:** Automate issue triage, status changes, and board updates using built-in workflows, GitHub Actions, or the API[1][4][7].
- **WIP limits:** Set column limits to visually indicate when work-in-progress exceeds a threshold; this does not enforce hard limits but highlights overages[1][3].
- **Cross-repository boards:** Manage issues and pull requests from multiple repositories in a single project board, supporting larger projects[2].
- **Integration:** Native integration with GitHub Issues, pull requests, and external tools (e.g., ONES Project, ZenHub, Slack, CI/CD tools) for enhanced reporting and notifications[2][4][5].

**4. Visualization & Insights**
- **Charts and analytics:** Create custom bar, column, line, and stacked area charts to track velocity, cumulative flow, and other metrics[1][9].
- **Real-time updates:** Boards reflect the latest status of issues and pull requests, with user presence indicators for collaboration[9].

---

## Key Limitations

| Limitation                        | Details                                                                                      |
|------------------------------------|---------------------------------------------------------------------------------------------|
| **Sprint/Backlog Management**      | No native, first-class concept of a "backlog" or "sprint"—workarounds use milestones, labels, or custom fields[3][7]. |
| **Story Points & Estimation**      | No built-in support for story points or estimation fields; teams must use custom fields or labels[3][1]. |
| **WIP Limits Enforcement**         | WIP (Work-In-Progress) limits are visual only; they do not prevent adding more cards to a column[3][1]. |
| **Advanced Agile Features**        | Lacks built-in burndown charts, velocity tracking, or sprint capacity planning found in tools like Jira[3][2]. |
| **Cross-Repo Automation**          | While cross-repo boards are supported, automation and filtering across multiple repos can be less seamless than in specialized tools[3][2]. |
| **Hierarchical Issue Linking**     | Parent-child, dependency, and relationship tracking are improving but still less mature than in some alternatives[9]. |
| **Reporting & Export**             | Reporting is improving, but exporting data and generating custom reports is less flexible than in enterprise PM tools[1][9]. |
| **Mobile Experience**              | Mobile support is available but less feature-rich than desktop[1][9]. |

---

## Best Practices & Recommendations

- **Use custom fields and labels** to simulate story points, priorities, and other agile concepts not natively supported[1][3].
- **Automate board updates** with GitHub Actions or third-party integrations to reduce manual work and improve traceability[4][2].
- **Set WIP limits** for columns to visualize bottlenecks, but supplement with team discipline since limits are not enforced[3][1].
- **Regularly review and refine** board structure, columns, and workflows to adapt to team needs and process changes[6].
- **Integrate with external tools** (e.g., ONES Project, ZenHub, Slack) for advanced reporting, notifications, and cross-team visibility if needed[2][5].

---

## Summary Table: GitHub Projects Kanban Board (2024–2025)

| Feature                        | Supported?         | Notes                                                                                   |
|-------------------------------|--------------------|-----------------------------------------------------------------------------------------|
| Custom columns & views        | Yes                | Fully customizable; supports Kanban, table, roadmap[1][6][8]                            |
| WIP limits                    | Visual only        | Highlights overages but does not enforce limits[3][1]                                   |
| Sprint/iteration support      | Partial            | Use iterations, milestones, or custom fields[1][9]                                      |
| Story points/estimation       | Workaround         | Use custom fields or labels[3][1]                                                       |
| Automation                    | Yes                | Built-in workflows, GitHub Actions, API[1][4][7]                                        |
| Cross-repo boards             | Yes                | Supports multi-repo projects[2]                                                         |
| Hierarchical issue linking    | Improving          | Parent-child, dependencies, and relationships evolving[9]                               |
| Reporting/analytics           | Basic to moderate  | Custom charts, but less advanced than Jira[1][9]                                        |
| Mobile support                | Yes                | Native apps, but less feature-rich than desktop[1][9]                                   |

---

**In summary:** GitHub Projects now provides a flexible, integrated Kanban board experience suitable for most agile teams, with ongoing improvements in automation, visualization, and cross-repo management. However, for advanced sprint planning, backlog management, and agile reporting, teams may still require workarounds or third-party tools to fill feature gaps[2][3][5][9].

## Citations

### 1. Sprint Planning with GitHub issues - Codetree

**URL:** https://codetree.com/guides/sprint-planning-github-issues

# Sprint Planning with GitHub issues

Curious about how to do Sprint Planning on GitHub? Below, we describe what sprints and sprint planning are, and how to do Sprint Planning on GitHub.

- What is a sprint?

- What is sprint planning?

- How to do sprint planning on GitHub

## What is a sprint?

A sprint is a fixed-length iteration of work e.g. two or four weeks. Sprints are used by agile teams that embrace the Scrum methodology. During each sprint, the development team focuses on completing the issues they committed to finishing in that sprint. Before each sprint, the team commits to the set of issues they’ll complete during a sprint planning session.

## What is Sprint Planning?

Sprint Planning is one of the four “ceremonies” of Scrum. The others are a Demo (showing the work completed in the previous sprint), a Daily Scrum (for the development team to sync up), and a Retrospective (for the team to review what went well and what didn’t go well in the last sprint).

During sprint planning, the development team and the product owner figure out what issues will be completed in the upcoming sprint.

Most agile teams will use a process similar to this:

- Each team should know their velocity. Velocity is a measure of amount of work the team can complete in a sprint based on the work they’ve completed in past sprints.

- Each issue should have an estimate (in time or points).

- The sum of those issues’ estimates is the amount of work that can be completed in the upcoming sprint.

For example, if your team’s velocity is 20 days of engineering work, and you have four issues each with an estimate of 5 days each, you can put those four issues into the upcoming sprint, but nothing more.... ## Planning your Sprints with GitHub

GitHub issues wasn’t built specifically for agile teams, but it’s possible for agile teams to use GitHub to plan sprints. We’ll cover the challenges with using GitHub to plan sprints, and then show you workarounds.... ### The challenges with using GitHub to plan Sprints

There are five main issues with using GitHub to plan Sprints.

- Issues live in multiple repositories

- No built-in notion of points

- No built-in notion of a backlog

- No Kanban board

- No way to see if your sprint fits your velocity

#### 1. Issues live in multiple repositories

If your issues live in multiple repositories (for example, you might have an API repo, an iOS repo, and a frontend repo), getting a view of all your issues across repos in a single place in GitHub is impossible. A tool like Codetree can help with that, but otherwise doing sprint planning in GitHub is challenging.

#### 2. No built-in notion of issue size

Scrum teams use points to estimate their issues. This is a key tenet of Scrum. “Points” aren’t a first-class citizen in GitHub, though you can use labels to estimate your issues as a workaround (see below).

#### 3. No built-in notion of a backlog

GitHub doesn’t have a built-in notion of a Backlog like purpose-built agile tools do. It’s not a huge deal, but something you need to think about when designing your process to live on GitHub.... #### 4. No Kanban board

GitHub has

__Projects__, which are a Kanban-style tool. But Projects are time- and labour-intensive to use. The main reason is because Projects aren’t driven by a query. For example, you can’t see these issues on a Project board: “Show me all issues in the January milestone assigned to Sally or Dave”. In order to see those issues in a Project, you need to add them manually, one by one.

With Codetree, you can see your issues on a Kanban board filtered on dimensions like label, milestone, assignee, and a lot more. There’s no need to add them manually to a Kanban board - you just select the issues you want to see and see them on a Kanban board.

#### 5. No way to see if your sprint fits your velocity

Since GitHub doesn’t have issue size as a first-class citizen, there’s no way to understand the amount of work you completed over the last few sprints. If you knew those, and averaged them, you’d understand what your team’s velocity was. This would help you plan the set of issues you could complete during sprint planning. We’ll show you a workaround to this, below.... ## Workarounds to use GitHub to plan Sprints

Now that we’ve covered the challenges with doing Sprint planning with GitHub, we’ll cover workarounds. There are four things to do to plan sprints with GitHub:

- Track your velocity

- Set up your Backlog

- Estimate your issues

- Move estimated issues to your Sprint

GitHub doesn’t have the notion of a “sprint”, but it does have a similar metaphor: a Milestone.

Each Milestone has only three elements: a Title, a Body, and an optional due date.

To start your sprint planning with GitHub, you’d create a Milestone. At Codetree our iterations last for one month, so we name them e.g. “June 2017” and set their due date to the end of the month.

Once you have a milestone, you’re ready to put issues into it. But first, you need to know what your team’s velocity is.... ### 2. Setting up your Backlog in GitHub

Your backlog is the queue of issues that you’ll pull from during sprint planning. At Codetree, we have a simple process to get an issue into the Backlog:

- New issues get added to Codetree with no Milestone

- We Triage unmilestoned issues regularly. During Triage, an issue will be:

- Closed, won’t fix

- Put into Backlog

- Put into current milestone (this really only happens for showstopper bugs)

We’ll also tag issues with things like “customer-request”, or “enhancement”, or “bug”, along with a priority (high / medium / low).

Once your backlog is set up and prioritized by your product owner, you need to make sure the set of issues you’re considering for the current sprint is estimated.

### 3. Estimating Issues in GitHub

Each team does estimation differently. Sometimes the dev lead does it, sometimes individual devs. One of the most effective ways we’ve seen is by using

__Planning poker__. It takes advantage of each team member’s knowledge to set an accurate estimate. Estimation is outside the scope of this article. But once you’ve tagged the set of issues at the top of the Backlog with a “size: n” label, you’re ready to plan your next sprint.... ### 4. Planning your Sprint

To plan your sprint, you’d visit your backlog, which should have been prioritized by your Product Owner. The only issues you’d consider for the sprint are the issues with a “size: n” label.

You’d pull as many issues as your velocity dictates you should into the sprint, and make sure that your Product Owner was game for the issues in the sprint (sometimes she’d want to make tradeoffs and fit two smaller features in instead of one larger one). To move an issue into your sprint, you’d just change its milestone:

In Codetree, you’d create a “Filter” to show all issues in your Backlog that have a size -- these are the issues that are eligible for the current sprint:

You could even save the filter for quick access during your next Sprint Planning session:

Once you’ve got your list of issues that are eligible for the current sprint, you’d simply change their milestone from “Backlog” to e.g. “July 2017”. Note they disappear from the view because you are seeing a list of issues in the “Backlog” milestone, but we’ve just moved them to the “July 2017” milestone:

You could also do this with a Kanban Board. You just drag issues from the Backlog to the ToDo column. Be sure to keep an eye on the top of the column to see how many points you've got in the current sprint.

Once you’re done with your planning session, you’ve got your next sprint all set. It’s time to get down to the fun part - writing and shipping some code!

### 2. Supercharge Your Workflow: Mastering GitHub Kanban Board for Streamlined Development

**URL:** https://ones.com/blog/knowledge/mastering-github-kanban-board-streamlined-development/

**Understanding GitHub Kanban Board: A Game-Changer for Project Management**

In the fast-paced world of software development, efficient project management is crucial for success. Enter the GitHub Kanban board, a powerful tool that has revolutionized how teams organize and track their work. By leveraging the principles of Kanban methodology within the GitHub ecosystem, developers can streamline their workflow, enhance collaboration, and boost productivity.

The GitHub Kanban board combines the versatility of GitHub’s project management features with the visual simplicity of Kanban. This integration allows teams to manage their tasks, issues, and pull requests in a highly intuitive and flexible manner. Whether you’re a seasoned developer or just starting your coding journey, mastering the GitHub Kanban board can significantly improve your project outcomes.

**Setting Up Your GitHub Kanban Board for Success**

To harness the full potential of a GitHub Kanban board, it’s essential to set it up correctly. Here’s a step-by-step guide to get you started:

- Navigate to your GitHub repository and click on the “Projects” tab.

- Create a new project and select the Kanban template.

- Customize your columns to reflect your workflow (e.g., To Do, In Progress, Review, Done).

- Add issues and pull requests to your board by converting them into cards.

- Organize your cards within the appropriate columns to visualize your workflow.... Remember, the key to an effective GitHub Kanban board lies in its simplicity and adaptability. Start with a basic structure and refine it as you become more familiar with your team’s needs and processes.

**Maximizing Efficiency with GitHub Kanban Board Features**

The GitHub Kanban board offers a range of features designed to enhance your project management experience. Here are some ways to leverage these tools for maximum efficiency:

**1. Automation:** Set up automated workflows to move cards between columns based on specific triggers, such as pull request approvals or issue status changes. This reduces manual work and keeps your board up-to-date.

**2. Labels and Filters:** Use labels to categorize your cards and filters to quickly find relevant information. This is particularly useful for large projects with numerous tasks.

**3. Assignees and Due Dates:** Assign team members to specific cards and set due dates to clarify responsibilities and deadlines. This promotes accountability and helps prevent bottlenecks.

**4. Milestones:** Link cards to milestones to track progress towards larger project goals. This provides a high-level view of your project’s advancement.

By utilizing these features, you can transform your GitHub Kanban board from a simple task list into a dynamic, collaborative workspace that drives your development process forward.

**Best Practices for Managing Your GitHub Kanban Board**... To truly master the GitHub Kanban board and optimize your workflow, consider implementing these best practices:

**1. Limit Work in Progress (WIP):** Set WIP limits for each column to prevent overloading and maintain a steady flow of work. This encourages team members to complete tasks before taking on new ones.

**2. Regular Board Reviews:** Conduct daily or weekly stand-ups to review the board, discuss progress, and identify any blockers. This keeps everyone aligned and helps address issues promptly.

**3. Continuous Improvement:** Regularly assess and refine your board structure and processes. Be open to feedback from your team and adapt your workflow as needed.

**4. Clear Card Descriptions:** Ensure each card has a clear, concise description of the task or issue. Include relevant links, screenshots, or additional context to minimize confusion.

**5. Use Checklists:** For complex tasks, break them down into smaller, manageable steps using checklists within the card. This helps track progress and ensures nothing is overlooked.

By adhering to these practices, you’ll create a more efficient, transparent, and collaborative development environment using your GitHub Kanban board.

**Integrating GitHub Kanban Board with Other Tools**

While the GitHub Kanban board is powerful on its own, integrating it with other tools can further enhance your project management capabilities. Here are some valuable integrations to consider:... **1. ONES Project:** ONES Project offers seamless integration with GitHub, allowing you to sync your Kanban board with a more comprehensive project management platform. This integration enables advanced reporting, resource management, and cross-project visibility, making it an excellent choice for teams looking to scale their project management practices.

**2. Slack:** Integrate your GitHub Kanban board with Slack to receive real-time notifications about board updates, new issues, or pull requests. This keeps your team informed without constantly checking the board.

**3. Time Tracking Tools:** Connecting your Kanban board to time tracking tools can help you measure productivity and estimate future project timelines more accurately.

**4. CI/CD Tools:** Integrate with continuous integration and deployment tools to automate your development pipeline, from code commits to production releases.

Remember, while these integrations can significantly enhance your workflow, it’s essential to choose tools that genuinely add value to your process rather than complicating it unnecessarily.

**Conclusion: Embracing the Power of GitHub Kanban Board**

Mastering the GitHub Kanban board is a game-changer for development teams seeking to streamline their workflow and boost productivity. By leveraging its features, following best practices, and integrating with complementary tools, you can transform your project management approach and deliver results more efficiently.... As you implement these strategies, remember that the ultimate goal of using a GitHub Kanban board is to enhance collaboration, increase transparency, and drive continuous improvement in your development process. Embrace the flexibility of the system, encourage your team to provide feedback, and be willing to adapt your approach as you learn what works best for your unique needs.

With practice and persistence, you’ll find that the GitHub Kanban board becomes an indispensable tool in your development arsenal, helping you navigate complex projects with ease and keeping your team aligned and motivated. So, take the plunge, start experimenting with your GitHub Kanban board today, and watch as your development workflow transforms into a model of efficiency and productivity.

### 3. Using GitHub to manage the product and sprint backlogs

**URL:** https://cristinasantamarina.com/2016/11/08/github-projects/

Product and sprint backlog management are two of the most critical tasks for product owners. There are many tools but with GitHub’s release of GitHub projects, managing them where developers already are could make it easier for teams to adopt these artifacts and improve their delivery. In this post, I explain how to use GitHub Projects to manage the product and sprint backlogs.

Remember my love for Kanban boards and how I am an advocate of GitHub and the ZenHub plugin for project management? Well Github has finally added Kanban board support for GitHub Issues! And it’s super easy to use.

### 1. Create issues as usual.

I usually create my new issues from the issues tab. Github issues can be used to log work needed as user stories, epics or tasks. GitHub does not natively differentiate amongst different work types, but you can use labels for this. If you go for user stories, I would not recommend using the user story format as the title of the issue, as the text would be hard to read. Instead, use descriptive issue titles and write the complete user story in the issue description.

### 2. Create and see projects on the new Projects tab

GitHub now has a project tab where you can see the different projects associated with your repository. You can have as many projects as you need in each repository, so this opens up a whole world of possibilities in terms of processes and structures.... ### 3. Create your Kanban Board’s columns

The standard is TO DO – DOING – DONE but GitHub is flexible and it lets you create the columns that best fit your team’s practices. For example, you can add a REVIEW column if you do code reviews in your pull requests or product reviews before deployment. I always stress that the tools and processes are at the service of the people working in the team, so adapt and change the columns until you find a configuration that works. More on this on my post about Kanban Boards.

### 4. Add and move cards

You can add new cards or convert existing GitHub issues into cards. Add a title, create a description that matches your requirements for ready work, and let members of your team move the cards across the boards as they advance in their work.

### 5. Seamless

You can see the status of each issue not just from the Kanban Board, but also from the detail view on GitHub. This way teams are not forced to change the way they interact with GitHub.

Kanban has become the de facto way to visualize progress on a product backlog, and many teams already use GitHub to manage their code repositories. Bringing Kanban to GitHub will rarely be a competition for more complete and specific project management tools (such as Jira by Atlassian) but will surely help the less structured teams get started with best practices and enjoy the benefits it helps the teams achieve.

As you can see from my screenshots I used the Issues and Kanban Board in GitHub to manage bots4healths in 2016. It was an uncomplicated solution and a great contribution to my organization and my communication with the people who helped me along the way. A simple Kanban Board can do wonders so get started today with a simple implementation like this one.

If you are considering getting more organized in the way you develop your projects but need help getting started don’t hesitate to reach out to me, I’m always happy to exchange thoughts and answer questions. We use Jira, and not GitHub issues, at The Neon Project, but we’re happy to help improve your development processes no matter what your tools are.

### 4. Sprint Planning with GitHub issues - Codetree

**URL:** https://codetree.com/guides/sprint-planning-github-issues

# Sprint Planning with GitHub issues

Curious about how to do Sprint Planning on GitHub? Below, we describe what sprints and sprint planning are, and how to do Sprint Planning on GitHub.

- What is a sprint?

- What is sprint planning?

- How to do sprint planning on GitHub

## What is a sprint?

A sprint is a fixed-length iteration of work e.g. two or four weeks. Sprints are used by agile teams that embrace the Scrum methodology. During each sprint, the development team focuses on completing the issues they committed to finishing in that sprint. Before each sprint, the team commits to the set of issues they’ll complete during a sprint planning session.

## What is Sprint Planning?

Sprint Planning is one of the four “ceremonies” of Scrum. The others are a Demo (showing the work completed in the previous sprint), a Daily Scrum (for the development team to sync up), and a Retrospective (for the team to review what went well and what didn’t go well in the last sprint).

During sprint planning, the development team and the product owner figure out what issues will be completed in the upcoming sprint.

Most agile teams will use a process similar to this:

- Each team should know their velocity. Velocity is a measure of amount of work the team can complete in a sprint based on the work they’ve completed in past sprints.

- Each issue should have an estimate (in time or points).

- The sum of those issues’ estimates is the amount of work that can be completed in the upcoming sprint.

For example, if your team’s velocity is 20 days of engineering work, and you have four issues each with an estimate of 5 days each, you can put those four issues into the upcoming sprint, but nothing more.... ## Planning your Sprints with GitHub

GitHub issues wasn’t built specifically for agile teams, but it’s possible for agile teams to use GitHub to plan sprints. We’ll cover the challenges with using GitHub to plan sprints, and then show you workarounds.... ### The challenges with using GitHub to plan Sprints

There are five main issues with using GitHub to plan Sprints.

- Issues live in multiple repositories

- No built-in notion of points

- No built-in notion of a backlog

- No Kanban board

- No way to see if your sprint fits your velocity

#### 1. Issues live in multiple repositories

If your issues live in multiple repositories (for example, you might have an API repo, an iOS repo, and a frontend repo), getting a view of all your issues across repos in a single place in GitHub is impossible. A tool like Codetree can help with that, but otherwise doing sprint planning in GitHub is challenging.

#### 2. No built-in notion of issue size

Scrum teams use points to estimate their issues. This is a key tenet of Scrum. “Points” aren’t a first-class citizen in GitHub, though you can use labels to estimate your issues as a workaround (see below).

#### 3. No built-in notion of a backlog

GitHub doesn’t have a built-in notion of a Backlog like purpose-built agile tools do. It’s not a huge deal, but something you need to think about when designing your process to live on GitHub.... #### 4. No Kanban board

GitHub has

__Projects__, which are a Kanban-style tool. But Projects are time- and labour-intensive to use. The main reason is because Projects aren’t driven by a query. For example, you can’t see these issues on a Project board: “Show me all issues in the January milestone assigned to Sally or Dave”. In order to see those issues in a Project, you need to add them manually, one by one.

With Codetree, you can see your issues on a Kanban board filtered on dimensions like label, milestone, assignee, and a lot more. There’s no need to add them manually to a Kanban board - you just select the issues you want to see and see them on a Kanban board.

#### 5. No way to see if your sprint fits your velocity

Since GitHub doesn’t have issue size as a first-class citizen, there’s no way to understand the amount of work you completed over the last few sprints. If you knew those, and averaged them, you’d understand what your team’s velocity was. This would help you plan the set of issues you could complete during sprint planning. We’ll show you a workaround to this, below.... ## Workarounds to use GitHub to plan Sprints

Now that we’ve covered the challenges with doing Sprint planning with GitHub, we’ll cover workarounds. There are four things to do to plan sprints with GitHub:

- Track your velocity

- Set up your Backlog

- Estimate your issues

- Move estimated issues to your Sprint

GitHub doesn’t have the notion of a “sprint”, but it does have a similar metaphor: a Milestone.

Each Milestone has only three elements: a Title, a Body, and an optional due date.

To start your sprint planning with GitHub, you’d create a Milestone. At Codetree our iterations last for one month, so we name them e.g. “June 2017” and set their due date to the end of the month.

Once you have a milestone, you’re ready to put issues into it. But first, you need to know what your team’s velocity is.... ### 2. Setting up your Backlog in GitHub

Your backlog is the queue of issues that you’ll pull from during sprint planning. At Codetree, we have a simple process to get an issue into the Backlog:

- New issues get added to Codetree with no Milestone

- We Triage unmilestoned issues regularly. During Triage, an issue will be:

- Closed, won’t fix

- Put into Backlog

- Put into current milestone (this really only happens for showstopper bugs)

We’ll also tag issues with things like “customer-request”, or “enhancement”, or “bug”, along with a priority (high / medium / low).

Once your backlog is set up and prioritized by your product owner, you need to make sure the set of issues you’re considering for the current sprint is estimated.

### 3. Estimating Issues in GitHub

Each team does estimation differently. Sometimes the dev lead does it, sometimes individual devs. One of the most effective ways we’ve seen is by using

__Planning poker__. It takes advantage of each team member’s knowledge to set an accurate estimate. Estimation is outside the scope of this article. But once you’ve tagged the set of issues at the top of the Backlog with a “size: n” label, you’re ready to plan your next sprint.... ### 4. Planning your Sprint

To plan your sprint, you’d visit your backlog, which should have been prioritized by your Product Owner. The only issues you’d consider for the sprint are the issues with a “size: n” label.

You’d pull as many issues as your velocity dictates you should into the sprint, and make sure that your Product Owner was game for the issues in the sprint (sometimes she’d want to make tradeoffs and fit two smaller features in instead of one larger one). To move an issue into your sprint, you’d just change its milestone:

In Codetree, you’d create a “Filter” to show all issues in your Backlog that have a size -- these are the issues that are eligible for the current sprint:

You could even save the filter for quick access during your next Sprint Planning session:

Once you’ve got your list of issues that are eligible for the current sprint, you’d simply change their milestone from “Backlog” to e.g. “July 2017”. Note they disappear from the view because you are seeing a list of issues in the “Backlog” milestone, but we’ve just moved them to the “July 2017” milestone:

You could also do this with a Kanban Board. You just drag issues from the Backlog to the ToDo column. Be sure to keep an eye on the top of the column to see how many points you've got in the current sprint.

Once you’re done with your planning session, you’ve got your next sprint all set. It’s time to get down to the fun part - writing and shipping some code!

### 5. Using GitHub to manage the product and sprint backlogs

**URL:** https://cristinasantamarina.com/2016/11/08/github-projects/

Product and sprint backlog management are two of the most critical tasks for product owners. There are many tools but with GitHub’s release of GitHub projects, managing them where developers already are could make it easier for teams to adopt these artifacts and improve their delivery. In this post, I explain how to use GitHub Projects to manage the product and sprint backlogs.

Remember my love for Kanban boards and how I am an advocate of GitHub and the ZenHub plugin for project management? Well Github has finally added Kanban board support for GitHub Issues! And it’s super easy to use.

### 1. Create issues as usual.

I usually create my new issues from the issues tab. Github issues can be used to log work needed as user stories, epics or tasks. GitHub does not natively differentiate amongst different work types, but you can use labels for this. If you go for user stories, I would not recommend using the user story format as the title of the issue, as the text would be hard to read. Instead, use descriptive issue titles and write the complete user story in the issue description.

### 2. Create and see projects on the new Projects tab

GitHub now has a project tab where you can see the different projects associated with your repository. You can have as many projects as you need in each repository, so this opens up a whole world of possibilities in terms of processes and structures.... ### 3. Create your Kanban Board’s columns

The standard is TO DO – DOING – DONE but GitHub is flexible and it lets you create the columns that best fit your team’s practices. For example, you can add a REVIEW column if you do code reviews in your pull requests or product reviews before deployment. I always stress that the tools and processes are at the service of the people working in the team, so adapt and change the columns until you find a configuration that works. More on this on my post about Kanban Boards.

### 4. Add and move cards

You can add new cards or convert existing GitHub issues into cards. Add a title, create a description that matches your requirements for ready work, and let members of your team move the cards across the boards as they advance in their work.

### 5. Seamless

You can see the status of each issue not just from the Kanban Board, but also from the detail view on GitHub. This way teams are not forced to change the way they interact with GitHub.

Kanban has become the de facto way to visualize progress on a product backlog, and many teams already use GitHub to manage their code repositories. Bringing Kanban to GitHub will rarely be a competition for more complete and specific project management tools (such as Jira by Atlassian) but will surely help the less structured teams get started with best practices and enjoy the benefits it helps the teams achieve.

As you can see from my screenshots I used the Issues and Kanban Board in GitHub to manage bots4healths in 2016. It was an uncomplicated solution and a great contribution to my organization and my communication with the people who helped me along the way. A simple Kanban Board can do wonders so get started today with a simple implementation like this one.

If you are considering getting more organized in the way you develop your projects but need help getting started don’t hesitate to reach out to me, I’m always happy to exchange thoughts and answer questions. We use Jira, and not GitHub issues, at The Neon Project, but we’re happy to help improve your development processes no matter what your tools are.

## Metadata

```json
{
  "planId": "plan_46",
  "executionTime": 84126,
  "replanned": false
}
```

## Reasoning Insights

- Query complexity: medium (1.30)
- Detected domains: recent
- Temporal focus: specific timeframe
- Using advanced heuristic analysis

**Confidence:** 95.0%

## Planning Log

```
🎯 GOAP Planning & Execution Log
================================
🧠 Strange Loop Reasoning:
  • Query complexity: medium (1.30)
  • Detected domains: recent
  • Temporal focus: specific timeframe
  • Using advanced heuristic analysis
  • Confidence: 95.0%

📋 Plan Execution Summary:
  • Steps executed: 4
  • Success: Yes
  • Replanned: No
```

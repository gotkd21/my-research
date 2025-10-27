# Search Results

**Query:** Azure DevOps O365 Microsoft 365 integration capabilities API extensibility
**Date:** 2025-10-27T14:11:49.337Z

## Answer

Azure DevOps and Microsoft 365 (formerly Office 365) offer a range of integration capabilities, with robust API extensibility for automation, workflow orchestration, and compliance scenarios. Integration can be achieved through native Microsoft APIs, connectors, and third-party automation platforms, supporting both code-first and no-code approaches.

**Key Integration Capabilities**

- **Identity and Access Integration:**  
  Microsoft 365 uses Microsoft Entra ID (formerly Azure Active Directory) for identity management, enabling single sign-on (SSO), user synchronization, and secure access to both Azure DevOps and Microsoft 365 resources[2]. This foundational integration supports unified authentication and access control across both platforms.

- **Workflow Automation and Data Sync:**  
  Azure DevOps can be integrated with Microsoft 365 applications (such as Outlook, Teams, Excel, and Planner) to automate workflows. Common scenarios include:
  - Creating or updating Azure DevOps work items based on emails or calendar events in Office 365.
  - Sending notifications to Teams or Outlook when DevOps work items change.
  - Syncing DevOps data with Excel for bulk editing or reporting[2][4][6][8].
  - Automating project management tasks, such as updating Planner tasks from DevOps bugs or work items[2][6][8].

- **Event-Driven Integration:**  
  Azure DevOps supports webhooks and service hooks, enabling real-time event notifications to external systems, including Microsoft 365 apps. For example, a completed build in DevOps can trigger an action in Outlook or Teams[1].

- **No-Code/Low-Code Integration Platforms:**  
  Tools like Zapier, Zoho Flow, and Tray.io provide visual workflow builders to connect Azure DevOps and Microsoft 365 without writing code. These platforms support a wide range of triggers (e.g., new work item, build completed) and actions (e.g., send email, create calendar event, update contact)[2][6][7][8][10].

- **Bulk Data Operations:**  
  Azure DevOps supports integration with Excel for bulk import, export, and update of work items. The Office Integration add-in for Excel is still supported for these scenarios, though integration with Microsoft Project is deprecated[4][9].

- **Compliance and Security Integration:**  
  Microsoft 365 compliance solutions can be extended to external data sources, including Azure DevOps, using Microsoft Graph APIs and partner-built connectors. This enables unified compliance management, e-discovery, and data loss prevention (DLP) across both platforms[5].

**API Extensibility**

- **Azure DevOps APIs:**  
  Azure DevOps offers comprehensive REST APIs and .NET/Java SDKs for programmatic access to all major services (work items, builds, releases, etc.). These APIs support automation, custom integrations, and extension development[1][9].
  - **Authentication:** Supports managed identities, service principals, and OAuth via Microsoft Entra ID for secure, scalable integrations[1].
  - **Extensibility:** Developers can build custom extensions, subscribe to system alerts, and create marketplace solutions[1][9].

- **Microsoft 365 APIs:**  
  Microsoft Graph is the primary API for accessing Microsoft 365 data and services. It enables integration with Teams, Outlook, SharePoint, Planner, and more. Recent enhancements include:
  - **Graph API for Teams DLP:** Enables custom data loss prevention solutions for Teams messages[5].
  - **Teams Export API:** Supports exporting Teams messages for compliance and archiving[5].
  - **Advanced e-Discovery API:** Automates legal and compliance workflows across Microsoft 365 data[5].
  - **Microsoft Information Protection SDK:** Allows labeling and protection of documents and emails, with programmatic enforcement of compliance policies[5].

- **Copilot Connectors and Semantic Indexing:**  
  Microsoft has introduced Copilot Connectors (formerly Graph Connectors), allowing Azure DevOps data to be indexed and made available to Microsoft 365 Copilot. This enables AI-powered search and knowledge retrieval across organizational data, with new scoping options for granular control[1].

**Supported Integration Patterns**

| Integration Scenario                | Approach/Tooling                                      | API/Connector Support         |
|-------------------------------------|-------------------------------------------------------|------------------------------|
| Identity & SSO                     | Microsoft Entra ID integration                        | Microsoft Graph, Entra APIs  |
| Workflow Automation                 | Zapier, Zoho Flow, Power Automate, Tray.io            | REST APIs, Webhooks          |
| Bulk Data Operations                | Excel integration, CSV import/export                  | Office Integration Add-in    |
| Real-time Notifications             | Service hooks, webhooks                               | REST APIs, Service Hooks     |
| Compliance & Security               | Microsoft Graph APIs, Information Protection SDK      | Graph API, MIP SDK           |
| AI-powered Knowledge Retrieval      | Copilot Connectors, Semantic Index                    | Copilot Connectors, Graph    |
| Custom Extensions                   | Azure DevOps Marketplace, custom REST API solutions   | REST APIs, .NET/Java SDKs    |

**Security and Best Practices**

- Use managed identities or service principals for production integrations.
- Apply the principle of least privilege for API permissions.
- Enable audit logging and monitor API usage for compliance[1].
- Avoid deprecated authentication methods (e.g., username/password)[1].

**Limitations and Deprecations**

- The Azure DevOps Office Integration add-in is no longer supported for Microsoft Project; only Excel integration remains supported for bulk work item operations[4][9].
- For advanced project management, use native Azure DevOps features or third-party extensions from the marketplace[4].

**Recent and Emerging Capabilities (2025)**

- Enhanced Copilot Connectors for Azure DevOps, supporting granular project scoping and semantic indexing for AI-powered search in Microsoft 365[1].
- New Graph APIs for Teams DLP, message export, and advanced e-discovery, enabling deeper compliance automation[5].
- Azure Functions and Durable Functions for building scalable, event-driven integrations and AI agent orchestration[1].

In summary, Azure DevOps and Microsoft 365 offer deep integration capabilities through APIs, connectors, and extensibility frameworks, supporting a wide range of automation, compliance, and AI-driven scenarios. Integration can be achieved via both code-first and no-code approaches, with strong support for security, compliance, and future-facing AI capabilities[1][2][4][5][6][8][9].

## Citations

### 1. Azure DevOps Microsoft Office 365 Integration

**URL:** https://zapier.com/apps/azure-devops/integrations/office-365

# Connect Azure DevOps and Microsoft Office 365 to power AI-driven automation

- No-code AI automation

- Full audit trails and controls

- SOC 2 and GDPR compliant

- Easy visual workflow builder

- 8,000+ apps, 450+ AI tools

- Free tier available

## Launch your first automated workflow

Start with a template that brings Azure DevOps and Microsoft Office 365 together. Build enterprise-grade automation in minutes.

Our most popular template

### Create new Azure DevOps work items from new matching emails in Microsoft Office 365DetailsTry it

### Top companies trust Zapier to automate work that solves their unique business problems—no coding required.

## How Zapier works

Zapier makes it easy to integrate Azure DevOps with Microsoft Office 365 - no code necessary. See how you can get setup in minutes.

### Choose a trigger

A trigger is the event that starts your Zap—like a "Completed Build" from Azure DevOps.

### Add your action

An action happens after the trigger—such as "Create Event" in Microsoft Office 365.

### You’re connected!

Zapier seamlessly connects Azure DevOps and Microsoft Office 365, automating your workflow.

## Supported triggers and actions

Zapier helps you create workflows that connect your apps to automate repetitive tasks. A trigger is an event that starts a workflow, and an action is an event a Zap performs.... ## Zapier is the automation platform of choice for 87% of Forbes Cloud 100 companies in 2023

93%

Customers who say using Zapier has made them better at their job

25m

Customers have created over 25 million Zaps on the platform

6 mins

The average user takes less than 6 minutes to set up a Zap

## Learn how to automate Microsoft Office 365 on the Zapier blog

### Make work flow with AI

## Frequently Asked Questions about Azure DevOps + Microsoft Office 365 integrations

New to automation with Zapier? You're not alone. Here are some answers to common questions about how Zapier works with Azure DevOps and Microsoft Office 365

## How can I integrate Azure DevOps with Microsoft Office 365?

You can integrate Azure DevOps with Microsoft Office 365 using various automation and integration platforms. You might set up workflows where tasks created in Azure DevOps automatically update a planner task in Microsoft Teams, ensuring everyone stays aligned with project progress.

## What triggers can I use for Azure DevOps and Office 365 integration?

Common triggers include new work items, updates to work items, or changes in the build status in Azure DevOps. These triggers can initiate actions such as sending notifications through Outlook or updating Excel spreadsheets within Office 365.... ## Are there actions that can be automated between Azure DevOps and Office 365?

Yes, actions like creating a task in Microsoft Planner for new bugs reported in Azure DevOps or sending an email through Outlook when a work item is updated can be automated to streamline your development workflow.

## Is it possible to automate communication between teams using this integration?

Absolutely. You can set up rules that post updates from Azure DevOps directly into Teams channels or send summary emails via Outlook when a sprint starts or ends. This ensures transparent and efficient communication across teams.

## Can I update Office 365 applications directly from Azure DevOps activity?

Updates based on activities like code commits or work item completions can be configured to reflect directly in Office 365 apps such as adding rows to Excel sheets, updating Planner tasks, or scheduling meetings in Teams.

## How do I handle security and permissions when integrating these platforms?

Maintain strict controls over who has access by using OAuth tokens for authentication, ensuring that only authorized personnel can trigger actions that impact critical data shared between Azure DevOps and Office 365.

## What should be done if an integration workflow fails?

If a workflow fails, check the trigger responses and debug any errors indicated in the logs. Adjust your authentication settings if necessary, and ensure all services are operational. Detailed logging within our platform helps identify issues swiftly.

### 2. Azure DevOps Microsoft Office 365 Integration

**URL:** https://zapier.com/apps/azure-devops/integrations/office-365

# Connect Azure DevOps and Microsoft Office 365 to power AI-driven automation

- No-code AI automation

- Full audit trails and controls

- SOC 2 and GDPR compliant

- Easy visual workflow builder

- 8,000+ apps, 450+ AI tools

- Free tier available

## Launch your first automated workflow

Start with a template that brings Azure DevOps and Microsoft Office 365 together. Build enterprise-grade automation in minutes.

Our most popular template

### Create new Azure DevOps work items from new matching emails in Microsoft Office 365DetailsTry it

### Top companies trust Zapier to automate work that solves their unique business problems—no coding required.

## How Zapier works

Zapier makes it easy to integrate Azure DevOps with Microsoft Office 365 - no code necessary. See how you can get setup in minutes.

### Choose a trigger

A trigger is the event that starts your Zap—like a "Completed Build" from Azure DevOps.

### Add your action

An action happens after the trigger—such as "Create Event" in Microsoft Office 365.

### You’re connected!

Zapier seamlessly connects Azure DevOps and Microsoft Office 365, automating your workflow.

## Supported triggers and actions

Zapier helps you create workflows that connect your apps to automate repetitive tasks. A trigger is an event that starts a workflow, and an action is an event a Zap performs.... ## Zapier is the automation platform of choice for 87% of Forbes Cloud 100 companies in 2023

93%

Customers who say using Zapier has made them better at their job

25m

Customers have created over 25 million Zaps on the platform

6 mins

The average user takes less than 6 minutes to set up a Zap

## Learn how to automate Microsoft Office 365 on the Zapier blog

### Make work flow with AI

## Frequently Asked Questions about Azure DevOps + Microsoft Office 365 integrations

New to automation with Zapier? You're not alone. Here are some answers to common questions about how Zapier works with Azure DevOps and Microsoft Office 365

## How can I integrate Azure DevOps with Microsoft Office 365?

You can integrate Azure DevOps with Microsoft Office 365 using various automation and integration platforms. You might set up workflows where tasks created in Azure DevOps automatically update a planner task in Microsoft Teams, ensuring everyone stays aligned with project progress.

## What triggers can I use for Azure DevOps and Office 365 integration?

Common triggers include new work items, updates to work items, or changes in the build status in Azure DevOps. These triggers can initiate actions such as sending notifications through Outlook or updating Excel spreadsheets within Office 365.... ## Are there actions that can be automated between Azure DevOps and Office 365?

Yes, actions like creating a task in Microsoft Planner for new bugs reported in Azure DevOps or sending an email through Outlook when a work item is updated can be automated to streamline your development workflow.

## Is it possible to automate communication between teams using this integration?

Absolutely. You can set up rules that post updates from Azure DevOps directly into Teams channels or send summary emails via Outlook when a sprint starts or ends. This ensures transparent and efficient communication across teams.

## Can I update Office 365 applications directly from Azure DevOps activity?

Updates based on activities like code commits or work item completions can be configured to reflect directly in Office 365 apps such as adding rows to Excel sheets, updating Planner tasks, or scheduling meetings in Teams.

## How do I handle security and permissions when integrating these platforms?

Maintain strict controls over who has access by using OAuth tokens for authentication, ensuring that only authorized personnel can trigger actions that impact critical data shared between Azure DevOps and Office 365.

## What should be done if an integration workflow fails?

If a workflow fails, check the trigger responses and debug any errors indicated in the logs. Adjust your authentication settings if necessary, and ensure all services are operational. Detailed logging within our platform helps identify issues swiftly.

### 3. Resolve Azure DevOps and Office integration issues

**URL:** https://learn.microsoft.com/en-us/azure/devops/boards/backlogs/office/tfs-office-integration-issues?view=azure-devops

Resolve common Azure DevOps Office integration issues - Azure Boards | Microsoft Learn... # Resolve Azure DevOps and Office integration issues

- 2025-09-19

Feedback

**Azure DevOps Services | Azure DevOps Server | Azure DevOps Server 2022 | Azure DevOps Server 2020**

Azure DevOps integrates with Microsoft Office applications, primarily Excel and Project, to enable bulk editing and management of work items. This integration relies on the Azure DevOps Office Integration add-in, which adds a **Team** ribbon to your Office applications.

Important

The Azure DevOps Office integration add-in is no longer supported and might not function with current versions of Office or browsers. Microsoft doesn't provide updates or fixes for this add-in. For bulk work item operations, use the CSV import/export functionality, which is the recommended and supported approach.

Common scenarios where you might encounter integration issues include:

- **Missing Team ribbon**: The Azure DevOps Team ribbon doesn't appear in Excel or other Office applications
- **Add-in not loading**: The Azure DevOps add-in fails to load or is disabled
- **Authentication problems**: Sign-in issues after password changes or organizational updates
- **Publishing errors**: Data conflicts or validation errors when updating work items from Office
- **Installation conflicts**: Issues arising from installing Office and Visual Studio in different orders

This article provides step-by-step solutions for the most common Azure DevOps Office integration problems. Before troubleshooting, ensure you have the necessary prerequisites and understand the current state of Office integration support.

Important

**Microsoft Project Integration is no longer supported**

Microsoft Project Integration and the
```
TFSFieldMapping
```
command are discontinued for:

- Visual Studio 2019 and later versions (including Azure DevOps Office Integration)
- Azure DevOps Server 2020 and later versions
- Azure DevOps Services

**What still works:** Microsoft Excel integration remains fully supported for bulk import and update of work items.

**Recommended alternatives:**

- **Delivery Plans** - Native Azure DevOps feature for project planning and cross-team tracking
- **Project management extensions** - Browse the Azure DevOps Marketplace for current Gantt chart and project management solutions
- **Third-party integrations** - Many project management tools offer Azure DevOps connectors for seamless workflow integration... ## Install Azure DevOps Integration 2019

This tool allows you to connect to Azure Boards from Excel. To install the Azure DevOps Integration 2019 tool, follow these steps:

1. Download the Azure DevOps Office Integration 2019 tool.
2. Install the tool by running the downloaded file.
3. Restart Excel to see the **Team** ribbon.

If you still don't see the **Team** ribbon, do the steps in the following sections.

## Enable the Azure DevOps add-in
1. In Excel, select **File** > **Options**.
2. Select **Add-ins** > **COM Add-ins** from the *Manage* dropdown menu > **Go**.
3. Make sure there's a check in the **Team Foundation Add-in** box.
4. Restart Excel.

The **Team** ribbon shows.

If the **Team** ribbon doesn't appear at next launch, the load behavior of the add-in might be changed, so do these next steps.

### Update the registry
1. Launch the Registry Editor from your Windows Start Menu by entering
   ```
   regedit
   ```
   in the Search or Run box.
2. Go to one of the following paths containing the **TFCOfficeShim.Connect.[version]** folder:

   Note

   If there are multiple folders with the same name, select the one with the highest version number.

   - ```
   HKEY_CURRENT_USER\SOFTWARE\Microsoft\Office\Excel\Addins
   ```
   (if this key doesn't exist, try one of the following options)
   - ```
   HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Office\Excel\Addins
   ```
   - ```
   HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Microsoft\Office\Excel\Addins
   ```
3. Double-select to open **LoadBehavior** and set the value data field to
   ```
   3
   ```
   . If the value is
   ```
   0
   ```
   the **Team** ribbon doesn't load.
4. Select **OK** and restart Excel.

   For more information about the LoadBehavior entry, see Registry Entries for VSTO Add-ins, LoadBehavior values.... ## Verify if the add-in is disabled
1. From the Excel **File** menu, select **Options**.
2. Choose **Add-ins** and from the *Manage* dropdown menu and select **Disabled Items** > **Go**.
3. If you see *Azure DevOps Add In* in the list, choose it and select **Enable**.... ### Run the Gacutil tool
1. Open the Visual Studio Command Prompt and choose to run it as an administrator.
2. Run the following commands based on your software:

   |Software|Commands|
   |--|--|
   |Microsoft 365|``` GACUTIL /I C:\Windows\assembly\GAC_MSIL\Policy.14.0.Microsoft.Office.Interop.Excel\15.0.0.0__71e9bce111e9429c\Policy.14.0.Microsoft.Office.Interop.Excel.dll ```
   ``` GACUTIL /I C:\Windows\assembly\GAC_MSIL\Policy.14.0.office\15.0.0.0__71e9bce111e9429c\Policy.14.0.Office.dll ```|
   |Office 2016 and Office 2013|``` GACUTIL /I C:\Windows\assembly\GAC_MSIL\Policy.12.0.Microsoft.Office.Interop.Excel\15.0.0.0__71e9bce111e9429c\Policy.12.0.Microsoft.Office.Interop.Excel.dll ``` <\br>
   ``` GACUTIL /I C:\Windows\assembly\GAC_MSIL\Policy.12.0.office\15.0.0.0__71e9bce111e9429c\Policy.12.0.Office.dll ```|
   |Office 2010|``` GACUTIL /I C:\Windows\assembly\GAC_MSIL\Policy.12.0.Microsoft.Office.Interop.Excel\14.0.0.0__71e9bce111e9429c\Policy.12.0.Microsoft.Office.Interop.Excel.dll ``` <\br>
   ``` GACUTIL /I C:\Windows\assembly\GAC_MSIL\Policy.12.0.office\14.0.0.0__71e9bce111e9429c\Policy.12.0.Office.dll ```|
3. After you successfully run the
   ```
   GACUTIL
   ```
   commands, restart Excel and look for the Azure DevOps Integration Tool for Office add-in.

If the previous steps don't help, try the next steps:

1. Repair Office.
2. Uninstall Office and then reinstall Office.
3. Contact Microsoft via the Developer Community.... ## User can't sign in to Azure DevOps from Excel after password change

If you changed your network password and start receiving authentication errors with the new account info, you might be experiencing a known issue. The token stored in Visual Studio is no longer valid, but the system doesn’t recognize the need to refresh it. You don't need to take any action; the token expires eventually, and authentication begins working again, though the delay is unpredictable. Use the following workaround to manually remove the token.

### Remove the token from the registry
1. Close all open Excel instances.
2. Save and then clear the registry path by running the following commands from an elevated Command Prompt (run as administrator):

   ```
   reg export HKEY_CURRENT_USER\SOFTWARE\Microsoft\VSCommon\14.0\ClientServices\TokenStorage\VisualStudio\VssApp %TEMP%\oicreds.reg

   ```

   ```
   reg delete HKEY_CURRENT_USER\SOFTWARE\Microsoft\VSCommon\14.0\ClientServices\TokenStorage\VisualStudio\VssApp

   ```
3. Open Excel and it prompts for sign-in when it connects to Azure DevOps.

Wait until the token expires or delete this reg key every time a password changes if configured in a way that causes this issue.... ## Resolve TF80070: An error occurred while performing the operation

The TF80070 error typically occurs due to assembly binding conflicts between different versions of the Newtonsoft.Json library used by Azure DevOps Office integration and other installed applications.

### Symptoms

You might encounter this error when you:

- Attempt to connect to Azure DevOps from Excel
- Open or refresh work item lists in Excel
- Publish changes from Excel to Azure DevOps... ## Related content
- Bulk modify work items (web portal)
- Bulk import or update work items using CSV files
- FAQs: Work in Excel connected to Azure Boards
- Add or remove add-ins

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

### 4. Integrate Azure DevOps with Office 365 seamlessly | Zoho Flow

**URL:** https://www.zohoflow.com/en-in/apps/azure-devops/integrations/office-365/

# Integrate Azure DevOps with Office 365

Send information between Azure DevOps and Office 365 automatically, without writing any code, using Zoho Flow.

#### Build your own integrations between Azure DevOps and Office 365

Connect Azure DevOps and Office 365 with over 1000+ apps and build your own integrations using our no-code drag and drop builder and comprehensive workflow elements

## Supported triggers and actions

Integrate Azure DevOps and Office 365 using the below triggers and actions

### All Triggers - A trigger kickstarts the flow

#### Build completed

Triggers when a build is completed

#### Comment added to work item

Triggers when a comment is added to a work item

#### Work item created

Triggers when a work item is created

#### Work item updated

Triggers when a work item is updated

#### Code pushed

Triggers when a code is pushed to Github

#### Event updated

Triggers when any detail of an existing event is updated

#### Calendar added

Triggers when a new calendar is added

#### Contact added

Triggers when a new contact is added

#### Event added

Triggers when a new event is added in the selected calendar

#### Email received

Triggers when a new email is received

### All Actions - Actions are the automated tasks

#### Add comment to work item

Adds a comment to the specified work item

#### Create work item

Creates a new work item

#### Relate workitem

Relates workitem with another

#### Update work item

Updates the specified work item based on ID

#### Add user

Adds a new account user

#### Send email

Creates and sends an email to a recipient

#### Create event

Creates a new event in the selected calendar

#### Create contact

Creates a new contact

#### Update event

Updates the details of an existing event by ID

#### Update contact

Updates the details of an existing contact by ID

#### Update user

Updates the details of a user by ID

#### Fetch event

Fetches the details of an existing event by title or ID

#### Find contact folder

Finds a contact folder using name

#### Invite user

Invites the specified user to your group

#### Fetch user

Fetches the details of a user by display name

#### Fetch contact

Fetches the details of an existing contact by name... ## What is Azure DevOps?

Azure DevOps is a Microsoft product that provides version control, reporting, requirements management, project management, automated builds and more.

## What is Office 365?

Office 365 is a suite of cloud apps by Microsoft. You can manage all your services from one place, collaborate with colleagues, and access data across devices.

### Similar apps

#### Webhook triggers

Receive your data from a wider range of services in multiple formats, like JSON, form data, and plain text.Learn more >

#### Logic

Create customized business workflows by including advanced logic elements like if-then branches, time delays, and more.Learn more >

#### Custom functions

Write simple scripting functions to format data, call web APIs, send emails, and more.Learn more >

Once we put Flow into place, we saw zero errors through manual entry and significantly faster, simpler order processing. Learn more

All the interactions, including customer relationship management, are automated and pre-determined in Zoho Flow. This allows our employees to concentrate on the tasks that are more important than the manual data inputs. Learn more

Zoho Flow has helped us add a new sales channel. It has helped us integrate our existing and new sales channels, and manage our inventory in real time. Learn more

### 5. Integrate Azure DevOps with Office 365 seamlessly - Zoho Flow

**URL:** https://www.zohoflow.com/en-ca/apps/azure-devops/integrations/office-365/

# Integrate Azure DevOps with Office 365

Send information between Azure DevOps and Office 365 automatically, without writing any code, using Zoho Flow.

#### Build your own integrations between Azure DevOps and Office 365

Connect Azure DevOps and Office 365 with over 950+ apps and build your own integrations using our no-code drag and drop builder and comprehensive workflow elements

## Supported triggers and actions

Integrate Azure DevOps and Office 365 using the below triggers and actions

### All Triggers - A trigger kickstarts the flow

#### Comment added to work item

Triggers when a comment is added to a work item

#### Code pushed

Triggers when a code is pushed to Github

#### Work item created

Triggers when a work item is created

#### Work item updated

Triggers when a work item is updated

#### Build completed

Triggers when a build is completed

#### Event updated

Triggers when any detail of an existing event is updated

#### Contact added

Triggers when a new contact is added

#### Calendar added

Triggers when a new calendar is added

#### Email received

Triggers when a new email is received

#### Event added

Triggers when a new event is added in the selected calendar

### All Actions - Actions are the automated tasks

#### Relate workitem

Relates workitem with another

#### Add comment to work item

Adds a comment to the specified work item

#### Create work item

Creates a new work item

#### Update work item

Updates the specified work item based on ID

#### Create contact

Creates a new contact

#### Send email

Creates and sends an email to a recipient

#### Add user

Adds a new account user

#### Create event

Creates a new event in the selected calendar

#### Update event

Updates the details of an existing event by ID

#### Update user

Updates the details of a user by ID

#### Update contact

Updates the details of an existing contact by ID

#### Fetch event

Fetches the details of an existing event by title or ID

#### Fetch user

Fetches the details of a user by display name

#### Invite user

Invites the specified user to your group

#### Find contact folder

Finds a contact folder using name

#### Fetch contact

Fetches the details of an existing contact by name... ## What is Azure DevOps?

Azure DevOps is a Microsoft product that provides version control, reporting, requirements management, project management, automated builds and more.

### Similar apps

#### Webhook triggers

Receive your data from a wider range of services in multiple formats, like JSON, form data, and plain text.Learn more >

#### Logic

Create customized business workflows by including advanced logic elements like if-then branches, time delays, and more.Learn more >

#### Custom functions

Write simple scripting functions to format data, call web APIs, send emails, and more.Learn more >

It is amazing what processes can be automated with Zoho Flow. It can be difficult to visualize what can be done. Ask the experts at Zoho Flow, they can tell you straight away and if it needs customization they will help you build it! Learn more

Zoho Flow was the deal-maker for the whole Zoho platform. For everyone who wants to use more than one Zoho app, Zoho Flow is a must. Learn more

Zoho Flow has automated our entire "Security Operations" process, saving us a lot of manual work and admin overhead, in turn enabling us to focus our efforts on providing clients with accurate and quality services.

## Metadata

```json
{
  "planId": "plan_13",
  "executionTime": 63346,
  "replanned": false
}
```

## Reasoning Insights

- Query complexity: medium (0.90)
- Using advanced heuristic analysis

**Confidence:** 85.0%

## Planning Log

```
🎯 GOAP Planning & Execution Log
================================
🧠 Strange Loop Reasoning:
  • Query complexity: medium (0.90)
  • Using advanced heuristic analysis
  • Confidence: 85.0%

📋 Plan Execution Summary:
  • Steps executed: 4
  • Success: Yes
  • Replanned: No
```

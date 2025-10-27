# Search Results

**Query:** AWS DevOps integration VB.NET legacy application modernization migration tools
**Date:** 2025-10-27T14:13:07.175Z

## Answer

To modernize and migrate **legacy VB.NET applications** to AWS with integrated DevOps practices, AWS provides a comprehensive set of tools and services that streamline assessment, porting, containerization, and deployment, while enabling automation and continuous delivery.

---

### Key AWS Tools for VB.NET Legacy Application Modernization

| Tool/Service                        | Purpose                                                                                  | VB.NET Support | DevOps Integration |
|-------------------------------------|------------------------------------------------------------------------------------------|:--------------:|:------------------:|
| **Porting Assistant for .NET**      | Analyzes and assists in porting VB.NET/.NET Framework apps to .NET 6+                    |      Yes       |      Indirect      |
| **AWS Toolkit for .NET Refactoring**| Visual Studio extension for code assessment, refactoring, and AWS deployment             |      Yes       |      Yes           |
| **AWS App2Container (A2C)**         | Containerizes legacy .NET (including VB.NET) web apps for ECS/EKS/Fargate                |      Yes       |      Yes           |
| **AWS Microservice Extractor**      | Assists in decomposing monoliths into microservices                                      |      Yes       |      Yes           |
| **AWS Migration Hub**               | Centralizes migration tracking and strategy recommendations                              |      Yes       |      Yes           |
| **AWS CodePipeline/CodeBuild**      | Enables CI/CD automation for build, test, and deployment                                 |      Yes       |      Yes           |
| **Amazon Q Developer**              | AI-powered assistant for large-scale modernization and migration planning                 |      Yes       |      Yes           |

---

### Modernization and Migration Workflow

1. **Assessment and Planning**
   - Use **Porting Assistant for .NET** to scan your VB.NET application, identify .NET 6+ compatibility issues, and generate a migration report with suggested replacements for incompatible APIs and NuGet packages[1][3].
   - **AWS Migration Hub** can help inventory your applications and recommend modernization paths based on your business goals and technical constraints[6][8].

2. **Porting to Modern .NET**
   - Port your VB.NET codebase to .NET 6+ using the Porting Assistant, which now supports VB.NET class libraries, web APIs, and console applications[1].
   - The **AWS Toolkit for .NET Refactoring** (Visual Studio extension) can further assist by identifying Windows-specific dependencies (e.g., IIS, Active Directory), suggesting code changes for Linux compatibility, and validating the refactored app on AWS[3][6].

3. **Containerization**
   - Use **AWS App2Container (A2C)** to containerize your modernized .NET application. A2C automates discovery, dependency analysis, and Docker image creation for legacy .NET apps, including those originally written in VB.NET[1][6].
   - Containerized apps can be deployed to **Amazon ECS**, **Amazon EKS**, or **AWS Fargate** for managed orchestration and scaling[1][4][6].

4. **Microservices Extraction (Optional)**
   - For monolithic applications, **AWS Microservice Extractor for .NET** helps identify and extract business domains into independent microservices, accelerating the transition to a microservices architecture[6].

5. **Database Modernization**
   - If your VB.NET app uses SQL Server, consider migrating to **Amazon Aurora PostgreSQL** using **Babelfish**, which allows SQL Server applications to run with minimal code changes[6].
   - Use **AWS Database Migration Service (DMS)** for minimal-downtime database migration[6].

6. **DevOps Integration**
   - Implement CI/CD pipelines using **AWS CodePipeline** and **AWS CodeBuild** to automate build, test, and deployment processes for your modernized application[6][8].
   - Integrate with **AWS CloudFormation** or **AWS CDK** for infrastructure as code, enabling repeatable and version-controlled deployments[1][6].

7. **Monitoring and Optimization**
   - Use **Amazon CloudWatch** and **AWS X-Ray** for application monitoring, logging, and performance tracing[6].
   - Optimize costs and performance by leveraging AWS Graviton processors for Linux-based .NET workloads[3][4].

---

### AI-Driven Modernization

- **Amazon Q Developer** introduces generative AI-powered agents that automate assessment, planning, and implementation of modernization tasks, including porting .NET Framework (including VB.NET) to cross-platform .NET, decomposing monoliths, and migrating workloads to AWS cloud services[1].
- These agents can accelerate modernization up to four times faster than traditional methods and enable collaborative, web-based transformation workflows[1].

---

### Best Practices and Considerations

- **Incremental Modernization:** Consider a phased approach—start with rehosting (lift-and-shift), then replatform (containerize), and finally refactor (port to .NET 6+, microservices)[3][6][8].
- **DevOps Automation:** Integrate CI/CD early to ensure rapid, reliable deployments and facilitate ongoing modernization[6][8].
- **Cost Optimization:** Porting to .NET 6+ and running on Linux/Graviton can reduce licensing and infrastructure costs[1][3][4].
- **Risk Mitigation:** Use AWS Migration Hub and Porting Assistant for thorough assessment and planning to minimize migration risks[6][8].

---

### Summary Table: AWS Modernization Tools for VB.NET

| Modernization Step         | AWS Tool/Service                  | VB.NET Support | DevOps Integration |
|---------------------------|-----------------------------------|:--------------:|:------------------:|
| Assessment & Planning     | Porting Assistant, Migration Hub  |      Yes       |      Indirect      |
| Code Porting              | Porting Assistant, Toolkit         |      Yes       |      Yes           |
| Containerization          | App2Container                     |      Yes       |      Yes           |
| Microservices Extraction  | Microservice Extractor             |      Yes       |      Yes           |
| Database Migration        | DMS, Babelfish                     |      Yes       |      Yes           |
| CI/CD Automation          | CodePipeline, CodeBuild            |      Yes       |      Yes           |
| AI-Driven Modernization   | Amazon Q Developer                 |      Yes       |      Yes           |

---

**In summary:**  
AWS provides a robust ecosystem for modernizing and migrating legacy VB.NET applications, with tools like Porting Assistant for .NET, App2Container, and AWS Toolkit for .NET Refactoring supporting the transition to .NET 6+, containerization, and cloud-native architectures. DevOps integration is achieved through AWS CodePipeline, CodeBuild, and infrastructure as code tools, while AI-powered solutions like Amazon Q Developer further accelerate and automate the modernization journey[1][3][6][8].

## Citations

### 1. Introducing Amazon Q...

**URL:** https://aws.amazon.com/blogs/devops/accelerate-large-scale-modernization-of-net-mainframe-and-vmware-workloads-using-amazon-q-developer/

# Accelerate large-scale modernization of .NET, mainframe, and VMware workloads using Amazon Q Developer

by Krishna Parab and Elio Damaggio on 16 APR 2025 in

Software runs the world – not just the new software applications built in modern languages and deployed on the most optimized cloud infrastructure, but also legacy software built over years and barely understood by the teams that inherit them. These legacy applications may have snowballed into monolithic blocks or may be fragmented across siloed on-premises infrastructure. The significant maintenance, security, and compliance challenges caused can create lasting implications for business performance and competitiveness. Therefore, transformation of legacy applications using modern languages, new frameworks, and cloud services has become an organizational imperative.

### Application modernization challenges

Modernization of software applications is a long and painful journey – requiring large teams of developers, domain experts, and consultants who first need to understand the application landscape, devise strategic modernization plans, and then tactically implement the plans in phases, typically over a span of many years. This process is linear, slow, and complex. Traditional labor-intensive modernization approaches incur significant costs and take years to leverage new cloud technologies and innovations for business-critical applications.

Generative AI can help with intelligent automation, domain expertise, and scalability to transform modernization journeys.... ### Introducing Amazon Q Developer transformation capabilities

Amazon Q Developer transformation capabilities

Amazon Q Developer, the most capable generative AI–powered assistant for software development, is now **the first generative AI-powered assistant for large-scale modernization and migration of .NET, mainframe, and VMware workloads**. This extends Q Developer’s transformation capabilities for Java upgrades launched in April 2024 to new types of workloads. Q Developer combines both foundational models and specialized tools based on AI and automated reasoning via **autonomous agents** that tackle workload-specific modernization steps spanning analysis, planning, and implementation.

Multifunctional teams, including consultants, IT experts, workload domain experts, and developers, can use a **unified web experience** to offload transformation tasks to Amazon Q Developer agents and transform hundreds of workloads at a time. The agents can port .NET Framework to cross-platform Linux-ready .NET, modernize COBOL applications on mainframes to Java applications on AWS, or virtualized workloads on VMware to scalable workloads on EC2. The modernization teams engage with Q Developer using natural language and share transformation objectives, code repositories, and context. Q Developer agents analyze artifacts like code segments, dependencies, and integrations, applying expertise from prior modernizations. They propose customized plans tailored to codebases, resource utilization, and objectives. The teams can then review, adjust, and approve the plans with iterative engagement with the agents. After the plans are approved, the agents implement the transformation keeping the modernization teams updated on milestones completed and blockers needing human guidance. The transformation journey is an interactive process between the modernization team and Q Developer, with modernization team maintaining control and visibility over the transformation.

Natural language chat with Q Developer AI agents... ### Faster, scalable, and better modernization

Amazon Q Developer enhances transformation in three primary ways – acceleration, scalability, and quality.

Amazon Q Developer automates and accelerates complex, multi-step processes. Agents conduct assessment and discovery of legacy artifacts to build documentation and dependency maps that improve the understanding of source assets. Most large-scale modernization projects are done in waves that need to be carefully planned. The agents develop modernization wave plans based on source dependencies, stated project goals, and teams can review and approve the plans. Thereafter, the goal-seeking autonomous agents handle implementation complexities to execute the plans. Customers using Amazon Q Developer can modernize **Windows .NET applications to Linux up to four times faster** than traditional methods and help customers **realize up to 40% savings in licensing costs**. **Migration Planning** for the sequence to transform monolith z/OS COBOL application code that takes months to accomplish with human subject matter experts, Amazon Q Developer generates **in minutes**. Q Developer agents **convert on-premises VMware network configurations into modern AWS equivalents in hours** vs. the weeks required with traditional manual approaches. The shorter time spent on manual modernization means more freedom for your team to focus on innovation.

Modernization has traditionally been a linear journey with multiple steps and dependencies on cross-functional teams with limited mechanisms for collaboration. This limits teams’ ability to tackle large-scale projects. Amazon Q Developer addresses the challenges by **task parallelization and web-based collaboration**. Multiple generative AI agents work simultaneously on tasks. Large monolithic applications can be decomposed along business functions like engineering, marketing, sales applications, and transformed in parallel. A unified web-based experience for large-scale transformation means multi-functional team members can collaborate with the autonomous agents, and review and approve key decisions in one place, enabling teams to execute larger and more complex projects in a given time.... Finally, the quality of transformation manifested in functional equivalence, security, and resilience of modernized applications determines the business outcomes like project ROI and operational performance. To ensure transformation quality, you need expertise in languages and frameworks like COBOL, Java, .NET; specialized steps like code base analysis, monolith decomposition, code refactoring, network translation; and domains like mainframe, virtualization, and cloud. You may not have the requisite expertise in your team. That is where Amazon Q Developer can help. **Q Developer agents are trained with specific domain expertise** to identify code dependencies and frameworks, replace deprecated code, upgrade to new language frameworks, incorporate security best practices, and validate upgraded workloads using workload-tailored plans. Your team can examine the agents’ recommendations, make informed decisions, and guide the modernization journey towards better outcomes like enhanced security, compliance, and performance.

Workloads supported by Amazon Q Developer transformation capabilities

### Next steps

Amazon Q Developer transformation capabilities are now available in preview. To learn more, please visit Q Developer web page featuring short demo videos and documentation that can get you started. Read the AWS News blogs that walk you through the unified web experience and IDE experience. Dive deeper into the transformation of specific workloads by reading the workload-specific blogs related to transformation of .NET, mainframe, and VMware workloads.

**About the author:**... ### Krishna Parab

Krishna B. Parab leads product marketing for Amazon Q Developer transformation capabilities. He has over 13 years of experience in product marketing and prior experience in engineering and product management. He has led marketing for Cisco Cloud, ServiceNow service management SaaS, Arm Pelion IoT platform, Automation Anywhere RPA platform, and AWS Mainframe Modernization service. Krishna’s educational background includes BTech, MS, and MBA degrees from IIT Bombay, UT Austin, and University of Michigan, respectively.

### Elio Damaggio

Elio Damaggio is the product lead for the transformation capabilities of Amazon Q Developer. With more than 15 years in tech, 11 patents, and a PhD in Computer Science, he is now looking for exciting ways to empower developers through AI.

TAGS:
.NET, Developer Tools, mainframe, modernization

### Resources

- AWS Developer Tools Blog
- AWS Frontend Web & Mobile Blog
- AWS Developers YouTube
- Amazon Q Developer
- AWS CDK
- AWS CloudFormation
- AWS CodePipeline
- AWS CodeBuild

### Follow

- ** AWS .NET on Twitter
- ** AWS Cloud on Twitter
- ** AWS on Reddit
- ** LinkedIn
- ** Twitch
- ** Email Updates

### 2. AWS Serverless Migration: Legacy App Modernization Guide

**URL:** https://awsforengineers.com/blog/aws-serverless-migration-legacy-app-modernization-guide/

Modernizing legacy applications by migrating to AWS serverless architecture offers scalability, reduced costs, and faster innovation. This guide covers:

**Analyzing**your existing application's structure, components, and dependencies **Planning**the migration approach - incremental or full rewrite **Refactoring**your application for serverless:

- Breaking down the monolith into microservices

- Adapting code for AWS Lambda, API Gateway, and Step Functions

- Containerizing with AWS Fargate... **Migrating**databases and handling external integrations **Implementing**serverless with Lambda, API Gateway, and Step Functions **Securing**your application with proper access controls and encryption **Monitoring**and debugging with CloudWatch and X-Ray **Optimizing**performance by reducing cold starts and leveraging caching **Controlling**costs through efficient resource allocation and cost management tools **Deploying**and testing with automated pipelines and infrastructure as code

By following best practices like event-driven design and addressing common challenges, you can successfully migrate legacy applications to a modern, scalable serverless architecture on AWS.... ### API Gateway for Event Handling

API Gateway is a managed service that allows developers to create APIs. It acts as an entry point for client requests, handling API routing, authentication, and authorization. API Gateway integrates seamlessly with Lambda, enabling event-driven architectures that scale automatically.... ### Step Functions for Workflows

Step Functions enables developers to build workflows and state machines. It provides a visual interface for designing workflows, allowing developers to orchestrate multiple Lambda functions and services into a single workflow. Step Functions ensures each step in the workflow is executed reliably, making it ideal for mission-critical applications.

By leveraging AWS Lambda, API Gateway, and Step Functions, developers can build scalable, secure, and efficient serverless applications that meet modern business demands. In the next section, we'll explore how to analyze your legacy application and identify opportunities for serverless migration.... ## Analyzing your legacy app

### Reviewing the app structure

Start by thoroughly examining your current application's structure. Understand how the different parts work together, including the user interface, business logic, and data access layers. Analyze the flow of requests and responses to see how the components interact.

### Finding smaller service candidates

Look for parts of the application that can be turned into smaller, independent services called microservices. These services should have a clear purpose and be able to work separately from the rest of the application. Consider the business functions of each part and how they can be broken down into smaller, more manageable services.... ### Checking dependencies and data

Assess the relationships between the different parts of the application. Identify the data stores used, such as databases, file systems, and messaging queues. Evaluate the data models and schemas used, and look for any potential issues or bottlenecks. This will help you plan effective migration strategies and ensure the new serverless architecture can handle the application's data and dependencies.

|Current Application|Serverless Migration|
|--|--|
|Monolithic structure|Microservices architecture|
|Tightly coupled components|Independent services|
|Scaling challenges|Automatic scaling|
|Complex dependencies|Managed dependencies|
|Outdated data models|Modern data storage|... ## Planning the Migration

When planning to move your old application to a serverless setup on AWS, you need to make some key decisions. This section will guide you through the important things to consider for a successful migration.... ### Estimating Resources Needed

To estimate the resources required for the migration, consider:

- How complex the application and its components are

- The number of developers and their expertise

- The time needed for testing and fixing issues

- The resources required for infrastructure and tools

Use a bottom-up approach, where you estimate the resources needed for each component and then add them up. This will help you create a more accurate and realistic plan for the migration.... ## Refactoring for serverless

### Breaking down the monolith

To modernize your legacy application, you'll need to break it down into smaller, independent services called microservices. Here's how:

1.

**Identify key functionalities**

Look at the different parts of your application and identify the important functionalities. These will become candidates for separate microservices.

2.

**Decompose the application**

Split the monolithic application into smaller, independent services that can be developed, deployed, and scaled separately.

3.

**Group functionalities into services**

Use frameworks like AWS Serverless Application Model (SAM) or the Serverless Framework to group related functionalities into microservices.... ### Adapting code for serverless

To run your code on serverless, you'll need to make some changes:

- Break down monolithic code into smaller functions or microservices.

- Use AWS Lambda functions to execute code in response to events like API calls or database changes.

- Use API Gateway to handle routing events to AWS Lambda functions.

- Use Step Functions to orchestrate the execution of AWS Lambda functions in a workflow.... ## Migrating data and integrations

Moving your data and integrations is a key step in modernizing your legacy application to a serverless architecture on AWS. This section will guide you through strategies for migrating databases to AWS services, handling third-party integrations, and ensuring data consistency during migration.... ### Migrating databases

Transferring your databases to AWS managed services like RDS, DynamoDB, and Aurora can be complex. You'll need to choose the right database service, design a migration strategy, and execute the migration with minimal downtime. Here are some methods:

**AWS Database Migration Service (DMS)**: AWS DMS makes it easy to migrate databases to AWS. It supports various sources and targets, including Oracle, SQL Server, MySQL, PostgreSQL, and more. **Native database tools**: Many databases provide tools for migrating data to AWS. For example, you can use the AWS S3 integration with Oracle Data Pump to migrate your Oracle database. **Third-party migration tools**: Several third-party tools can help migrate your databases to AWS, often with additional features beyond AWS DMS or native tools.... ### Handling external integrations

When migrating to a serverless architecture, you'll need to manage dependencies and integrations with external services. Here are some strategies:

**API Gateway**: Use API Gateway to route events to your AWS Lambda functions. This decouples your application logic from external integrations. **SQS and SNS**: Use Amazon SQS and SNS to handle message queues and event notifications between your application and external services. **API keys and secrets**: Use AWS Secrets Manager to securely store and manage API keys and secrets for external services.... ### Ensuring data integrity

Maintaining data integrity is critical during migration. Here are some techniques:

|Technique|Description|
|--|--|
|Data backup and restore|Regularly back up your data and test your restore process to ensure you can recover data in case of errors.|
|Data validation|Validate your data during migration to ensure accuracy and consistency.|
|Data transformation|Transform your data to ensure compatibility with your target database or service.|... ## Implementing serverless

### Deploying Lambda functions

Lambda functions are the core of serverless computing on AWS. To deploy them:



**Write and test your code**: Write your code in a supported language like Node.js or Python. Test it thoroughly before deployment.



**Configure function settings**: Set up function triggers, handlers, environment variables, and dependencies.



**Use a clear naming convention**: Give your Lambda functions descriptive names to easily identify and manage them.... ### Using Step Functions

Step Functions orchestrate multiple Lambda functions and AWS services into workflows:

|Benefit|Description|
|--|--|
|Simplify workflows|Break down complex workflows into smaller, manageable tasks.|
|Improve fault tolerance|Automatic retry and error handling mechanisms.|
|Increase visibility|Real-time monitoring and logging of workflows.|
Step Functions make it easier to manage and monitor complex workflows involving multiple services and functions.

###### sbb-itb-6210c22

### 3. AWS Modernization

**URL:** https://www.scribd.com/document/683070406/AWS-Modernization

AWS Modernization

AI-enhanced description

Microsoft WorkloadsReference GuideThis guide is intended for architects and developers who are exploring modernizing Microsoft Workloads (.NETapplications and SQL Server databases) to AWS. It provides guidance on the AWS modernization tools andrecommended approaches to help you accelerate your journey to cloud.

The flow diagram showcases how the AWS modernization tools can help to accelerate modernization at everystage of the modernization journey. These tools can be used in conjunction with each other or individuallybased on the requirements.

Table of ContentsMicrosoft Workloads Modernization Flow Diagram 2AWS Modernization Tools AWS Migration Hub Strategy Recommendations 3 Porting Assistant for .NET 4 AWS Microservice Extractor for .NET 5 AWS Toolkit for .NET Refactoring 6 AWS App2Container 7 AWS Modernization Calculator for Microsoft Workloads 8 Babelfish for Aurora PostgreSQL 9 AWS Data Migration Service 10 AWS Schema Conversion Tool 11Resources 12

© 2023 Amazon Web Services, Inc. or its affiliates. All rights reserved. 1 AWS Modernization Tools for Microsoft Workloads Microsoft Workloads (.NET framework applications and SQL Server databases) For calculating the cost of running modernized Microsoft workloads Migration Hub Strategy Recommendations AWS Modernization Migration Hub Strategy Recommendations Calculator for Microsoft discovers applications & databases and Workloads suggests different modernization paths and corresponding toolingDiscovery... Web Applications

ASP.NET Microsoft ASP.NET MVC WCF Windows Web Forms Service SQL Server Application Service Application Database

Refactor to No Refactor to No No Yes micro-services Replatform Refactor Replatform .NET6+ and .NET6+ Analyze .NET Yes Framework source Yes Yes Yes code for .NET 6+ compatibility Visual recommendations For analyzing schema For analyzing SQL scripts for monolithic to Analyze code conversion from SQL No Yes for compatibility with Server to MySQL, microservice(s) along in VisualAssessment

AWS Database AWS Microservice AWS Toolkit for .NET AWS Babelfish for Aurora Migration Service Extractor for .NET Refactoring Apps2Container PostgreSQL (DMS)

Babelfish for ASP.NET WCF Core App Windows Aurora PostgreSQL Amazon RDS for ASP.NET MVC App on .NET 6+ Blazor App on on Service on .NET SQL Server .NET 6+ .NET 6+ 6+ Amazon Aurora DatabaseFinal State

PostgreSQL Monolithic application split into AWS DMS can microservices and Applications are containerized ported to latest migrate data to (Windows containers) and framework Aurora MySQL or hosted on ECS/EKS Aurora PostgreSQL or Amazon Redshift .NET 6+ Applications with Microservices Windows Containers on Amazon ECS/EKS ASP.NET Amazon Aurora ASP.NET MVC Blazor App WCF Core App ASP.NET ASP.NET MVC WCF Windows MySQL/ App with with Micro- with Micro- Web Forms Application Service Service PostgreSQL or Micro-services services services Application Amazon Redshift... © 2023 Amazon Web Services, Inc. or its affiliates. All rights reserved. 2AWS Migration Hub StrategyRecommendationsEasily identify migration & modernization pathways

WHAT WHYPart of AWS Migration Hub, Strategy Recommendations • Identify the best-suited option(MHSR) analyzes your servers, application source-code, • Portfolio-wide recommendationsand databases to provide prescriptive modernizationrecommendations. • Understand how to migrate & modernize • Find the low-hanging fruit • Make informed decisions

HOW

1 2

Add Configure Data Sources Preferences Add application data Answer a few questions through an agentless app about your business data collector or app data preferences, such as goals. import.

© 2023 Amazon Web Services, Inc. or its affiliates. All rights reserved. 3Porting Assistant for .NETSimplify porting .NET Framework applications to modern .NET

WHAT WHYPorting Assistant for .NET (PA) is an analysis tool that Porting .NET Framework applications to modern .NETscans .NET Framework applications and generates a helps customers take advantage of the performance,modern .NET compatibility assessment, helping you port cost savings, and robust ecosystem of Linux. However,your applications to Linux faster. porting can be a significant manual effort. Application owners need to identify dependencies and resolve incompatible APIs.... 1 2

Assessment Scan Report PA scans .NET Fx apps to PA generates compatibilityfind APIs & NuGet packages report and suggests incompatible with .NET 6+. available replacements.

Public Assisted Dataset Porting The dataset PA uses is PA updates packages andpublicly available on GitHub changes project reference and includes data AWS has files for you to start porting.curated as well as data from Dependency other public sources. Visualization PA GUI visualizes dependencies within a solution file, helping assess the impact of changes.

© 2023 Amazon Web Services, Inc. or its affiliates. All rights reserved. 4AWS Microservice Extractor for .NETSimplify refactoring .NET applications

WHAT WHYAWS Microservice Extractor for .NET (MSE) simplifies • Faster app component identificationthe process of refactoring older monolithic apps into • Auto refactoring recommendationssmall code projects to build a microservices-basedarchitecture. • Assisted monolith refactoring • Porting Assistant for .NET integration • Available for use at no cost

1 2

Onboard Launch Application Visualization Provide access to buildable Visually group and labelsource code. Optionally run parts of the application tothe tool's profiler to collect create as independent runtime metrics. services.

5 3

© 2023 Amazon Web Services, Inc. or its affiliates. All rights reserved. 5AWS Toolkit for .NET RefactoringExpedite .NET modernization in Visual Studio... WHAT WHYAWS Toolkit for .NET Refactoring (TR) is a Visual Studio • Modernization recommendationsextension that helps developers refactor legacy .NET • Identifies IIS and AD dependenciesapplications to cloud-based alternatives on AWS. • Modifies code for Linux compatibility • Validates refactored app on AWS • All without leaving Visual Studio IDE

Assessment Porting TR scans your .NET TR assists with code application and identifies modifications to kickstart refactoring pathways and refactoring and enable configurations for Linux. Linux compatibility.

© 2023 Amazon Web Services, Inc. or its affiliates. All rights reserved. 6AWS App2ContainerContainerize and migrate .NET web applications

WHAT WHYAWS App2Container (A2C) is a command line tool for • Save on infrastructure & training costsmigrating and modernizing .NET web applications • Accelerate modernizationrunning in IIS on Windows into container format. It alsosupports Java applications. • Automated application analysis • Auto-generated container images • Containerize without code changes • Built-in automation pipeline integrationHOW

1 2

Discover & Analyze Extract & Containerize Create application Extract an application with inventory of your ASP.NET dependencies and create a applications and analyze Docker image. runtime dependencies.

© 2023 Amazon Web Services, Inc. or its affiliates. All rights reserved. 7AWS Modernization Calculatorfor Microsoft Workloads... WHAT WHYModernization Calculator for Microsoft Workloads • Estimate your modernization costs(MCMW) helps you estimate the cost of modernizing • Assess benefits of cloud technologiesyour Microsoft workloads to a new architecture, usingopen-source software and cloud-native services on • Reduce total cost of ownership (TCO)AWS. • Eliminate software license management • No AWS expertise required • No AWS account requiredHOW

1 2

© 2023 Amazon Web Services, Inc. or its affiliates. All rights reserved. 8Babelfish for Aurora PostgreSQLRun Microsoft SQL Server applications on PostgreSQL with little to no codechangeWHAT WHYBabelfish for Aurora PostgreSQL enables Amazon • Move to an open source databaseAurora PostgreSQL-Compatible Edition to understand • Migrate SQL Server apps to Auroracommands from applications written for Microsoft SQLServer. • Use same communication protocol • Fewer code changes needed • Accelerated, cost-effective migration • Built-in capability, no additional costHOW

1 2

5 3

© 2023 Amazon Web Services, Inc. or its affiliates. All rights reserved. 9AWS Data Migration ServiceMigrate databases with minimal downtime

WHAT WHYAWS Database Migration Service (AWS DMS) is a • Automated migrationmanaged migration and replication service that helps • Maintain HA and minimal downtimemove your database and analytics workloads to AWSquickly, securely, and with minimal downtime and zero • Migrate to same or different DBMSdata loss. • Migrate securely at low cost... Discover & Assess Convert DMS fleet advisor DMS Schema Conversion automatically inventories converts the source scheme and assesses your server and code to match the fleets. target database.

Simple to Use MigrateDMS is simple to use. There DMS creates a task to are no drivers or apps to connect source and targetinstall, and source database databases and initiates changes are not required in migration. most cases. Minimal Downtime Migrate your database to AWS with virtually no downtime. The source database is fully operational during the migration process.© 2023 Amazon Web Services, Inc. or its affiliates. All rights reserved. 10AWS Schema Conversion ToolConvert database schemas from one database engine to another

WHAT WHYAWS Schema Conversion Tool (SCT) simplifies database • Automated schema analysismigrations by automating schema analysis, • Assessment identifies action itemsrecommendations, and conversion at scale. • Converts views, SPs, & functions • Converts embedded SQL in code

5 3

© 2023 Amazon Web Services, Inc. or its affiliates. All rights reserved. 11ResourcesMicrosoft on AWS Partner Catalog

Technical GuidesMonolithic to Microservice Journey for .NET Applications Technical GuideModernize .NET Applications with Linux Containers Technical GuideReplatform .NET Applications with Windows Containers Technical GuideMicrosoft SQL Server 2019 to Amazon Aurora PostgreSQL Migration Playbook

### 4. [PDF] Migration strategies for large-scale legacy applications to AWS ...

**URL:** https://journalwjaets.com/sites/default/files/fulltext_pdf/WJAETS-2025-0992.pdf

refactoring—focusing on their effectiveness, decision frameworks, tools, performance outcomes, and risk mitigation. 
Through synthesis of academic literature, industrial case studies, and experimental evaluations, this paper provides a 
comprehensive overview of migration practices for legacy systems targeting AWS. Future research directions and open 
challenges are identified, encouraging a more automated, secure, and context-aware migration ecosystem.  
Keywords: Cloud Migration; Legacy Systems; AWS Cloud; Rehosting; Refactoring; Replatforming; Cloud Architecture; 
Cloud Adoption Framework (CAF); Enterprise Modernization; Application Migration 
1. Introduction
In the era of digital transformation, cloud computing has emerged as a cornerstone technology for modern enterprise 
IT infrastructure. Organizations around the globe are increasingly shifting their operational workloads from on-
premises systems to cloud environments in pursuit of greater scalability, cost efficiency, agility, and resilience [1]. 
Among the leading cloud service providers, Amazon Web Services (AWS) stands out as a dominant force, offering a 
comprehensive suite of services that facilitate infrastructure modernization, data analytics, security, and continuous 
integration/continuous deployment (CI/CD) practices [2]. 
One of the most critical and complex aspects of this transformation is the migration of large-scale legacy applications—
often monolithic in architecture and deeply embedded within an organization’s core business processes—to cloud-
native environments such as AWS. These applications, typically written in outdated programming languages, tightly 
coupled to specific hardware or operating systems, and lacking modern interfaces, pose significant challenges during 
migration. Nevertheless, migrating them to the cloud is increasingly seen as not just a technological upgrade, but a 
strategic imperative for digital competitiveness [3][4]. 
The relevance of this topic is underscored by the explosive growth in enterprise cloud adoption. According to Gartner, 
more than 85% of organizations will embrace a cloud-first principle by 2025, and cloud-native platforms will serve as 
the foundation for over 95% of new digital initiatives [5]. Furthermore, the global COVID-19 pandemic accelerated this 
trend by compelling businesses to adopt remote-first models, automate processes, and implement scalable 
infrastructures—all of which demand cloud-native capabilities. AWS, with its extensive ecosystem and robust service 
architecture, has become the preferred destination for organizations seeking to migrate complex legacy systems [6].... World Journal of Advanced Engineering Technology and Sciences, 2025, 15(03), 1673-1681 
 
1674 
Despite its growing importance, legacy application migration remains a high-risk endeavor, fraught with technical, 
organizational, and financial complexities. These include incompatibilities between legacy architectures and cloud-
native paradigms, difficulties in refactoring or rearchitecting old codebases, concerns over data integrity and 
compliance, and the lack of skilled personnel proficient in both legacy systems and modern cloud environments [7]. 
Many organizations also struggle to select the most appropriate migration strategy—ranging from "lift-and-shift" 
approaches to complete reengineering—which is critical for balancing costs, risks, and long-term value [8]. 
While numerous methodologies and tools have been proposed for facilitating cloud migration, there exists a notable 
gap in consolidated academic and industry reviews that systematically evaluate these strategies, particularly for large-
scale legacy systems. Current research tends to be fragmented, often focusing on narrow case studies, vendor-specific 
tools, or particular phases of the migration lifecycle. There is limited comprehensive analysis that juxtaposes different 
migration strategies within the AWS ecosystem, taking into account factors such as application criticality, data 
sensitivity, operational continuity, and cost-effectiveness [9].... Therefore, the purpose of this review is to critically examine the landscape of migration strategies for large-scale legacy 
applications to the AWS cloud ecosystem. The review synthesizes academic literature, industry best practices, and real-
world case studies to identify prevailing methodologies, technological tools, and frameworks that guide successful 
migration. It also highlights the current research gaps and challenges, and proposes future directions for both 
practitioners and researchers. 
In the sections that follow, readers can expect a structured exploration of (i) the classification of legacy applications and 
their characteristics; (ii) an overview of AWS services relevant to migration; (iii) a taxonomy of migration strategies 
including rehosting, replatforming, refactoring, repurchasing, and retiring; (iv) decision-making frameworks for 
strategy selection; (v) evaluation of current tools and techniques supporting migration; and (vi) an analysis of key 
challenges, limitations, and emerging trends. 
Table 1 Summary of Key Research Studies on Legacy Application Migration to AWS 
Year 
Title 
Focus 
Findings 
2010 
Cloud Migration: A Case Study of 
Migrating 
an 
Enterprise 
IT 
System to IaaS [10] 
Case 
study 
on 
enterprise migration 
Demonstrated... assessment, planning, migration execution, and optimization phases. The proposed theoretical model shown below is 
adapted from best practices in cloud migration frameworks and is aligned with AWS's own Cloud Adoption Framework 
(CAF) and the 7 R’s model (Retire, Retain, Rehost, Replatform, Refactor, Repurchase, Relocate) [20][21]. 
 
Figure 1 Block Diagram: High-Level Legacy Application Migration Framework to AWS 
2.2. Phases of the Model and Key Components 
2.2.1. Discovery and Inventory Analysis 
This stage involves cataloguing all applications, databases, services, and infrastructure components. The goal is to create 
a comprehensive dependency map and identify obsolete components. Tools such as AWS Migration Hub and Application 
Discovery Service are often used [22]. 
2.2.2. Assessment and Feasibility Analysis 
A SWOT analysis (Strengths, Weaknesses, Opportunities, Threats) helps determine technical feasibility. Considerations 
include data sensitivity, compliance, downtime tolerance, and technology stack compatibility [23]. 
2.2.3. Strategy Planning and Design 
This phase uses AWS's 7Rs model: 
• 
Rehost (Lift-and-shift) 
• 
Replatform (Lift-tinker-and-shift) 
• 
Refactor (Re-architect) 
• 
Repurchase, Retire, Retain, and Relocate 
A decision framework can be applied based on the criticality and complexity of applications [20][21]. 
2.2.4. Migration Execution 
This stage involves executing the selected strategy, often using AWS-native services:... World Journal of Advanced Engineering Technology and Sciences, 2025, 15(03), 1673-1681 
 
1676 
• 
AWS Server Migration Service (SMS) for rehosting 
• 
AWS Elastic Beanstalk or Fargate for replatforming 
• 
AWS Lambda, S3, and API Gateway for refactoring 
Automation tools such as AWS CloudEndure help ensure minimal downtime [24]. 
2.2.5. Testing and Validation 
Applications are validated using test scripts for: 
• 
Functional correctness 
• 
Performance (load tests via AWS CloudWatch) 
• 
Security (AWS Inspector, IAM policies review) 
Ensures that the migrated system meets pre-defined Service Level Agreements (SLAs) [25]. 
2.2.6. Optimization and Monitoring 
Post-migration, continuous monitoring is implemented using: 
• 
AWS CloudWatch, X-Ray, and Trusted Advisor 
• 
Cost optimization through AWS Cost Explorer and Compute Optimizer 
This phase enables performance tuning, scaling, and security hardening [26]. 
 
Figure 2 Visual Model: Legacy System Migration Life Cycle 
Below is a textual representation of a circular life-cycle model, where feedback loops ensure continuous improvement 
post-migration. 
This cyclical structure allows for iterative migration, often used in large enterprises where monolithic applications are 
broken into modules for phased migration [27]. 
2.2.7. In-Text Citations Summary 
This proposed model synthesizes principles from: 
• 
AWS Cloud Adoption Framework (CAF) 
• 
The 7Rs strategy 
• 
Best practices from systematic reviews and architectural case studies [20]-[27]. 
2.3. Experimental Results: Migration of Legacy Applications to AWS 
Legacy system migrations to AWS are evaluated across several performance and operational dimensions. This section 
compiles quantitative results from real-world studies and academic experiments, showcasing: 
• 
Performance improvements 
• 
Cost reduction metrics 
• 
Migration time comparisons 
• 
Risk factors and mitigation 
• 
Success rate of different strategies... World Journal of Advanced Engineering Technology and Sciences, 2025, 15(03), 1673-1681 
 
1679 
to mitigate these risks—such as AWS DMS, Application Discovery Service, and Well-Architected Tool—the burden still 
lies on organizations to develop migration roadmaps aligned with their specific contexts. 
Ultimately, success in legacy system migration depends on informed strategy selection, stakeholder involvement, 
phased execution, and continuous optimization—factors reinforced by AWS's Cloud Adoption Framework and the 7Rs 
migration model. 
3.1. Future Research Directions 
The field of legacy application migration is evolving rapidly, and several key areas require further exploration: 
3.2. AI-Assisted Migration Decision Tools 
The complexity involved in choosing the optimal migration path—whether to rehost, replatform, or refactor—calls for 
intelligent, automated decision support tools. Future research should focus on AI-based recommendation engines that 
analyze application architecture, performance history, and business goals to generate migration blueprints. 
3.3. Migration Automation and DevOps Integration 
Although tools like AWS CloudEndure and Server Migration Service (SMS) offer automation for specific phases, a fully 
integrated DevOps-driven pipeline for end-to-end migration remains underdeveloped. Emerging models like GitOps

### 5. Introducing Amazon Q...

**URL:** https://aws.amazon.com/blogs/devops/accelerate-large-scale-modernization-of-net-mainframe-and-vmware-workloads-using-amazon-q-developer/

# Accelerate large-scale modernization of .NET, mainframe, and VMware workloads using Amazon Q Developer

by Krishna Parab and Elio Damaggio on 16 APR 2025 in

Software runs the world – not just the new software applications built in modern languages and deployed on the most optimized cloud infrastructure, but also legacy software built over years and barely understood by the teams that inherit them. These legacy applications may have snowballed into monolithic blocks or may be fragmented across siloed on-premises infrastructure. The significant maintenance, security, and compliance challenges caused can create lasting implications for business performance and competitiveness. Therefore, transformation of legacy applications using modern languages, new frameworks, and cloud services has become an organizational imperative.

### Application modernization challenges

Modernization of software applications is a long and painful journey – requiring large teams of developers, domain experts, and consultants who first need to understand the application landscape, devise strategic modernization plans, and then tactically implement the plans in phases, typically over a span of many years. This process is linear, slow, and complex. Traditional labor-intensive modernization approaches incur significant costs and take years to leverage new cloud technologies and innovations for business-critical applications.

Generative AI can help with intelligent automation, domain expertise, and scalability to transform modernization journeys.... ### Introducing Amazon Q Developer transformation capabilities

Amazon Q Developer transformation capabilities

Amazon Q Developer, the most capable generative AI–powered assistant for software development, is now **the first generative AI-powered assistant for large-scale modernization and migration of .NET, mainframe, and VMware workloads**. This extends Q Developer’s transformation capabilities for Java upgrades launched in April 2024 to new types of workloads. Q Developer combines both foundational models and specialized tools based on AI and automated reasoning via **autonomous agents** that tackle workload-specific modernization steps spanning analysis, planning, and implementation.

Multifunctional teams, including consultants, IT experts, workload domain experts, and developers, can use a **unified web experience** to offload transformation tasks to Amazon Q Developer agents and transform hundreds of workloads at a time. The agents can port .NET Framework to cross-platform Linux-ready .NET, modernize COBOL applications on mainframes to Java applications on AWS, or virtualized workloads on VMware to scalable workloads on EC2. The modernization teams engage with Q Developer using natural language and share transformation objectives, code repositories, and context. Q Developer agents analyze artifacts like code segments, dependencies, and integrations, applying expertise from prior modernizations. They propose customized plans tailored to codebases, resource utilization, and objectives. The teams can then review, adjust, and approve the plans with iterative engagement with the agents. After the plans are approved, the agents implement the transformation keeping the modernization teams updated on milestones completed and blockers needing human guidance. The transformation journey is an interactive process between the modernization team and Q Developer, with modernization team maintaining control and visibility over the transformation.

Natural language chat with Q Developer AI agents... ### Faster, scalable, and better modernization

Amazon Q Developer enhances transformation in three primary ways – acceleration, scalability, and quality.

Amazon Q Developer automates and accelerates complex, multi-step processes. Agents conduct assessment and discovery of legacy artifacts to build documentation and dependency maps that improve the understanding of source assets. Most large-scale modernization projects are done in waves that need to be carefully planned. The agents develop modernization wave plans based on source dependencies, stated project goals, and teams can review and approve the plans. Thereafter, the goal-seeking autonomous agents handle implementation complexities to execute the plans. Customers using Amazon Q Developer can modernize **Windows .NET applications to Linux up to four times faster** than traditional methods and help customers **realize up to 40% savings in licensing costs**. **Migration Planning** for the sequence to transform monolith z/OS COBOL application code that takes months to accomplish with human subject matter experts, Amazon Q Developer generates **in minutes**. Q Developer agents **convert on-premises VMware network configurations into modern AWS equivalents in hours** vs. the weeks required with traditional manual approaches. The shorter time spent on manual modernization means more freedom for your team to focus on innovation.

Modernization has traditionally been a linear journey with multiple steps and dependencies on cross-functional teams with limited mechanisms for collaboration. This limits teams’ ability to tackle large-scale projects. Amazon Q Developer addresses the challenges by **task parallelization and web-based collaboration**. Multiple generative AI agents work simultaneously on tasks. Large monolithic applications can be decomposed along business functions like engineering, marketing, sales applications, and transformed in parallel. A unified web-based experience for large-scale transformation means multi-functional team members can collaborate with the autonomous agents, and review and approve key decisions in one place, enabling teams to execute larger and more complex projects in a given time.... Finally, the quality of transformation manifested in functional equivalence, security, and resilience of modernized applications determines the business outcomes like project ROI and operational performance. To ensure transformation quality, you need expertise in languages and frameworks like COBOL, Java, .NET; specialized steps like code base analysis, monolith decomposition, code refactoring, network translation; and domains like mainframe, virtualization, and cloud. You may not have the requisite expertise in your team. That is where Amazon Q Developer can help. **Q Developer agents are trained with specific domain expertise** to identify code dependencies and frameworks, replace deprecated code, upgrade to new language frameworks, incorporate security best practices, and validate upgraded workloads using workload-tailored plans. Your team can examine the agents’ recommendations, make informed decisions, and guide the modernization journey towards better outcomes like enhanced security, compliance, and performance.

Workloads supported by Amazon Q Developer transformation capabilities

### Next steps

Amazon Q Developer transformation capabilities are now available in preview. To learn more, please visit Q Developer web page featuring short demo videos and documentation that can get you started. Read the AWS News blogs that walk you through the unified web experience and IDE experience. Dive deeper into the transformation of specific workloads by reading the workload-specific blogs related to transformation of .NET, mainframe, and VMware workloads.

**About the author:**... ### Krishna Parab

Krishna B. Parab leads product marketing for Amazon Q Developer transformation capabilities. He has over 13 years of experience in product marketing and prior experience in engineering and product management. He has led marketing for Cisco Cloud, ServiceNow service management SaaS, Arm Pelion IoT platform, Automation Anywhere RPA platform, and AWS Mainframe Modernization service. Krishna’s educational background includes BTech, MS, and MBA degrees from IIT Bombay, UT Austin, and University of Michigan, respectively.

### Elio Damaggio

Elio Damaggio is the product lead for the transformation capabilities of Amazon Q Developer. With more than 15 years in tech, 11 patents, and a PhD in Computer Science, he is now looking for exciting ways to empower developers through AI.

TAGS:
.NET, Developer Tools, mainframe, modernization

### Resources

- AWS Developer Tools Blog
- AWS Frontend Web & Mobile Blog
- AWS Developers YouTube
- Amazon Q Developer
- AWS CDK
- AWS CloudFormation
- AWS CodePipeline
- AWS CodeBuild

### Follow

- ** AWS .NET on Twitter
- ** AWS Cloud on Twitter
- ** AWS on Reddit
- ** LinkedIn
- ** Twitch
- ** Email Updates

## Metadata

```json
{
  "planId": "plan_22",
  "executionTime": 76810,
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

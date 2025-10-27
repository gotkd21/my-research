# Search Results

**Query:** GitLab CI/CD automation DevOps pipeline auto-scaling runners kubernetes docker container registry deployment automation 2024
**Date:** 2025-10-27T14:14:29.835Z

## Answer

## GitLab CI/CD Automation with Auto-Scaling Runners, Docker, Kubernetes, and Deployment Automation in 2024

GitLab offers a comprehensive platform for DevOps, integrating version control with CI/CD capabilities. This integration enables teams to automate software development workflows efficiently, ensuring high-quality outputs by streamlining builds, tests, and deployments[2][3]. Here's a detailed overview of how GitLab CI/CD can be utilized for automation, auto-scaling runners, Docker, Kubernetes, and deployment automation.

### GitLab CI/CD Overview

GitLab CI/CD is a component of the GitLab platform that automates software build, test, and deployment processes. It provides tools for developers to automate testing, build software, and deploy it efficiently[2]. The platform combines version control and CI/CD in a single interface, enhancing collaboration and speeding up software delivery[3].

### Key Components of GitLab CI/CD

1. **GitLab Runners**: These are system processes that execute jobs in pipelines as specified in the `.gitlab-ci.yml` configuration file. Runners can operate on various environments, including virtual machines, bare-metal, Docker containers, or Kubernetes clusters[2][6].

2. **.gitlab-ci.yml File**: This YAML file defines the CI/CD pipeline configuration, specifying how jobs are run, stages they belong to, triggers, and dependencies among them[2][6].

3. **CI/CD Variables**: These variables allow for dynamic customization of jobs and stages during pipeline execution, storing parameters, secrets, or environment settings[2].

4. **Pipelines and Jobs**: Pipelines represent workflows consisting of sequential stages, each containing jobs that perform different tasks like building, testing, or deploying code[2].

### Auto-Scaling Runners

GitLab Runner autoscaling allows for automatic scaling of runners on public cloud instances. This feature handles increased CI/CD job loads by running multiple jobs simultaneously on cloud infrastructure. It supports container orchestration solutions like Kubernetes clusters (AWS EKS, Azure, on-premise) and Red Hat OpenShift[2].

To configure autoscaling, you need to set up a runner manager, which continuously polls GitLab for jobs and interacts with cloud infrastructure to create new instances for job execution[2].

### Docker and Kubernetes Integration

1. **Docker Integration**: GitLab CI/CD can build Docker images and push them to container registries. Runners can be deployed in Docker containers, allowing for flexible execution environments[3][5].

2. **Kubernetes Integration**: GitLab supports deploying applications to Kubernetes clusters. You can use the `.gitlab-ci.yml` file to define deployment stages that apply Kubernetes manifests, enabling automated deployment of applications to Kubernetes environments[5][7].

### Deployment Automation

Deployment automation in GitLab CI/CD involves defining stages in the `.gitlab-ci.yml` file that handle deployment tasks. For Kubernetes deployments, you can use `kubectl` commands to apply deployment and service configurations[5].

### Best Practices and Future Directions

- **Security and Compliance**: Integrate security testing and compliance checks into pipelines to ensure code quality and compliance[1].
- **Performance Optimization**: Use strategies like parallel processing and caching to optimize pipeline performance[6].
- **GitOps with ArgoCD**: Integrate ArgoCD for automated deployment synchronization with Git repositories, ensuring consistent application states across environments.

In summary, GitLab CI/CD offers robust automation capabilities, integrating well with Docker, Kubernetes, and auto-scaling runners. It supports comprehensive deployment automation, making it a powerful tool for modern DevOps practices.

## Citations

### 1. GitLab Runner Autoscaling

**URL:** https://docs.gitlab.com/runner/runner_autoscale/

# GitLab Runner Autoscaling

- Tier: Free, Premium, Ultimate

- Offering: GitLab.com, GitLab Self-Managed, GitLab Dedicated

You can use GitLab Runner autoscaling to automatically scale the runner on public cloud instances. When you configure a runner to use autoscaler, you can handle increased CI/CD job loads by running multiple jobs simultaneously on your cloud infrastructure.

In addition to the autoscaling options for public cloud instances, you can use the following container orchestration solutions for hosting and scaling a runner fleet.

- Red Hat OpenShift Kubernetes clusters

- Kubernetes clusters: AWS EKS, Azure, on-premise

- Amazon Elastic Container Services clusters on AWS Fargate... ## Configure the runner manager

You must configure the runner manager to use GitLab Runner Autoscaling, both the Docker Machine Autoscaling solution and the GitLab Runner Autoscaler.

The runner manager is a type of runner that creates multiple runners for autoscaling. It continuously polls GitLab for jobs and interacts with the public cloud infrastructure to create a new instance to execute jobs. The runner manager must run on a host machine that has GitLab Runner installed. Choose a distribution that Docker and GitLab Runner supports, like Ubuntu, Debian, CentOS, or RHEL.

- Create an instance to host the runner manager. This

**must not**be a spot instance (AWS), or spot virtual machine (GCP, Azure).

- Install GitLab Runner on the instance.

- Add the cloud provider credentials to the Runner Manager host machine.

You can host the runner manager in a container. For GitLab-hosted runners, the runner manager is hosted on a virtual machine instance.

### Example credentials configuration for GitLab Runner Docker Machine Autoscaling

This snippet is in the

`runners.machine` section of the

`config.toml` file.

```

[runners.machine]

IdleCount = 1

IdleTime = 1800

MaxBuilds = 10

MachineDriver = "amazonec2"

MachineName = "gitlab-docker-machine-%s"

MachineOptions = [

"amazonec2-access-key=XXXX",

"amazonec2-secret-key=XXXX",

"amazonec2-region=eu-central-1",

"amazonec2-vpc-id=vpc-xxxxx",

"amazonec2-subnet-id=subnet-xxxxx",

"amazonec2-zone=x",

"amazonec2-use-private-address=true",

"amazonec2-security-group=xxxxx",



```

The credentials file is optional. You can use an AWS Identity and Access Management (IAM) instance profile for the runner manager in the AWS environment. If you do not want to host the runner manager in AWS, you can use the credentials file.... ## Implement a fault-tolerant design

Start with at least two runner managers that use the same runner tags to create a fault-tolerant design and prevent runner manager host failures.

For example, on GitLab.com, multiple runner managers are configured for

hosted runners on Linux.

Each runner manager has the tag

`saas-linux-small-amd64`.

Use observability and runner fleet metrics when you adjust autoscaling parameters to balance efficiency and performance for your organization’s CI/CD workloads.

## Configure runner autoscaling executors

After you configure the runner manager, configure the executors specific to autoscaling:

You should use the Instance and Docker Autoscaling executors, as these comprise the technology that replaces the Docker Machine autoscaler.

### 2. GitLab CI CD automation (Docker, Kubernetes, Terraform, and more…)

**URL:** https://www.youtube.com/watch?v=zBrP8MzA5y0

've made a full tutorial about this. Of course, you will find a link to it in the description. So, check that out. And all you have to do to simply enable GitLab CI/CD in all of your projects is create
{ts:382} agitabi.l file where you can add all of your instructions and settings and then find or create some GitLab runners for your projects. Now that's the next concept I have to explain. What the hell is a runner? Well, runners are simply agents that executes the task that you have defined in the CI/CD pipeline. So
{ts:402} this is where the code validation, the testing or the deployment process are actually running on and a runner can be anything from a simple Linux, Windows or Mac OS machine to a virtual machine running on a hypervisor like Proxmox or you can even deploy a GitLab runner in a docker container. So the way how you
{ts:421} deploy this GitLab runner is completely up to you. You can even deploy a fleet of different GitLab runners as many as you need, which is really important because some of the programs or automation pipelines that you want to run won't work on every environment and every operating system or technology. Of course, I just give you a very basic example. when you want to build a docker... {ts:443} container image automatically from your source code in the git repository that doesn't really work so great when the runner itself is also running in the docker container so this is also called docker in docker and it really doesn't have a great performance and so on so that's where you might want to install a separate runner just for building docker
{ts:462} images and install this on a virtual machine or if you're going to build container images for the ARM infrastructure it doesn't work so well on an x8 86 architecture. So you might run another GitLab runner on a Raspberry Pi for example for faster building ARM images. So these are some usual type of
{ts:482} workflows where you might want to control multiple runners and use tags in your automation pipelines to specifically use that infrastructure that you need for this automation pipeline. But we will go through the pipelines in a second here. Just to simplify this tutorial, I will only show you how to deploy a GitLab runner in a
{ts:500} Docker compos project. That's what I'm using in my home lab as well. But just keep in mind that it doesn't necessarily have to be the preferred deployment for everything and there are different possibilities on how you can set up a GitLab runner. Adjust that depending on the environment that you want to use it for. All right, so let... {ts:558} can register and create new runners. It's very simple. You just click on new instance runner and then you can give this runner specific tag. So again, the tags can be used in the automation pipeline to define which runner to use for what type of task. If you don't want to use tags and you just use this runner for all of your jobs, you can also click
{ts:576} on run untag jobs. There are also some other optional configurations. If you only want to use that runner in protected branches only. But usually you don't need to configure anything else here. Just click on create runner. Now you can choose where you want to install this. If you want to install this on Linux, Mac or Windows, Google Cloud, or
{ts:594} maybe you want to use containers like Docker or Kubernetes. So below you find instructions on how to do that. But of course you probably know um I've created a boiler plate for adding a new GitLab runner using Docker Compose. So therefore, I just go to my Git repository. So here I'm collecting all of the Docker Compos templates for all
{ts:614} of my videos and projects. And here you should see a new folder that is called GitLab Runner. So let... 's open a new terminal connection to one of my test servers here and create a new directory called GitLab Runner. Let's CD into this and open it in VS Code. Let's go into the project directory and let's create the compos.l file. And I also want to
{ts:636} create a config directory for the config file. So let's also grab that here that is written in toml by the way. So I think now we should go through some of the configuration settings in here. First let's start with the docker compose file. So that's very simple. It
{ts:653} just deploys the latest image of the Alpine uh gitlab runner. I also want to give it a container name. Just call it gitlab runner one. I think that's fine. And then of course we need to mount the config autotoml file into the containers file system where the runner process can
{ts:669} find it. And what we also need to do is we need to pass in the docker socket. So you might wonder why the heck do we need the docker socket? Well the process is how it runs. The GitLab runner itself will run in a Docker container. But if
{ts:684} you start a new automation process, it will spawn a new Docker container with a temporary process where all of the automation steps are running and then afterward it deletes it. So this is done by the configuration setting here in the config file executor docker. So there... {ts:1105} git repository? By default, these automation pipelines will always run when you push or merge code. There are rules where you can define. So only when you merge or push code to a specific branch, this specific script should run... 's do some practical stuff with it because we have a compost file in this project here that will spawn a new enginex container. Yeah. And it has a config file and an enginex config and
{ts:1347} an HTML content like test website. And maybe we want to use Gitlabci to automatically deploy this compos project to one of my testing servers so that I don't need to take care of logging into the server pulling down the latest version from the updated repository and
{ts:1366} deploying this because one of the processes that I really often use is I usually don't use the latest image tags. I have a specific version of the image that I want to use and whenever my git repository updates with the new image version, the natural process is that I would have to log into my testing server, pull down the latest image and
{ts:1384} restart the container with the new image. And I'm using GitLab CI to automate this deployment for me. So let's try to replicate this with this test project here and deploy the engineext um compose project on my testing server. All right. So what we need to do is we can just leave the test script stage in here. I think it's not
{ts:1406} going to hurt us. But in a new deployment stage, we will define a new command. So what we need for this, we need a little more preparation here because um this is just invoking a simple test script. But of course if we want to do something useful and deploy a docker container we have to copy the... 'm using this is that I only execute this deploy command if the commit branch is main. So when I'm doing some testing or
{ts:2129} I push it to a testing branch, this of course should not deploy it on my production infrastructure. It should only deploy to production when I push or commit something to the main branch. Yeah. And that's how I change the rules. And what I also found out is sometimes I have multiple deployments defined in a git repository and I only want to run
{ts:2148} the deployment when something changes in that specific compos file. This is how you can also define it in the rules. You can say if the commit branch is main and the commit changes this compos file only then the changes have to be applied to
{ts:2165} the infrastructure and the same I'm doing it for the homelab configuration. So if the if anything in the config folder changes this automation pipeline will copy the new configuration to the remote server. So what I can do is I never need to log into my remote Lux machine. I can just change the stuff in
{ts:2184} the Git repository and then it's automatically checked and verified and deployed. But I also have uh done other cool things. So example, if you go to home lab here and let... 's the IP address that I
{ts:2345} got. Oh, I also added another test entry before. I think this is just so cool and it saves you a lot of time. Again, if I want this to be removed, yeah, remove it. And I'm done. I don't have to take care if uh the DNS server is updated. The automation pipeline is doing that entirely in the background for me. So
{ts:2364} these are just a few test examples on how I'm using GitLab CI/CD to automate anything in my infrastructure that is somehow tied to a Git repository. Of course, you can add many more things. Adding third party applications, adding APIs, using CI pipelines to invoke web hooks or create a sophisticated build
{ts:2384} process for your application and code project. But I hope as I I think most of you guys probably are not directly working in software development and more working in system administration maybe devops or networking. It it gave you some better understanding and some practical use cases in the scope of
{ts:2402} automated service deployments or provisioning infrastructure that are more relatable to a CIS admin job or something like this. And if you're up for more content then make sure to hit the like and subscribe button. A big thanks goes out to all of my supporters on YouTube and Patreon. So, thank you guys so much. You make all these free

### 3. GitLab Runner Autoscaling

**URL:** https://docs.gitlab.com/runner/runner_autoscale/

# GitLab Runner Autoscaling

- Tier: Free, Premium, Ultimate

- Offering: GitLab.com, GitLab Self-Managed, GitLab Dedicated

You can use GitLab Runner autoscaling to automatically scale the runner on public cloud instances. When you configure a runner to use autoscaler, you can handle increased CI/CD job loads by running multiple jobs simultaneously on your cloud infrastructure.

In addition to the autoscaling options for public cloud instances, you can use the following container orchestration solutions for hosting and scaling a runner fleet.

- Red Hat OpenShift Kubernetes clusters

- Kubernetes clusters: AWS EKS, Azure, on-premise

- Amazon Elastic Container Services clusters on AWS Fargate... ## Configure the runner manager

You must configure the runner manager to use GitLab Runner Autoscaling, both the Docker Machine Autoscaling solution and the GitLab Runner Autoscaler.

The runner manager is a type of runner that creates multiple runners for autoscaling. It continuously polls GitLab for jobs and interacts with the public cloud infrastructure to create a new instance to execute jobs. The runner manager must run on a host machine that has GitLab Runner installed. Choose a distribution that Docker and GitLab Runner supports, like Ubuntu, Debian, CentOS, or RHEL.

- Create an instance to host the runner manager. This

**must not**be a spot instance (AWS), or spot virtual machine (GCP, Azure).

- Install GitLab Runner on the instance.

- Add the cloud provider credentials to the Runner Manager host machine.

You can host the runner manager in a container. For GitLab-hosted runners, the runner manager is hosted on a virtual machine instance.

### Example credentials configuration for GitLab Runner Docker Machine Autoscaling

This snippet is in the

`runners.machine` section of the

`config.toml` file.

```

[runners.machine]

IdleCount = 1

IdleTime = 1800

MaxBuilds = 10

MachineDriver = "amazonec2"

MachineName = "gitlab-docker-machine-%s"

MachineOptions = [

"amazonec2-access-key=XXXX",

"amazonec2-secret-key=XXXX",

"amazonec2-region=eu-central-1",

"amazonec2-vpc-id=vpc-xxxxx",

"amazonec2-subnet-id=subnet-xxxxx",

"amazonec2-zone=x",

"amazonec2-use-private-address=true",

"amazonec2-security-group=xxxxx",



```

The credentials file is optional. You can use an AWS Identity and Access Management (IAM) instance profile for the runner manager in the AWS environment. If you do not want to host the runner manager in AWS, you can use the credentials file.... ## Implement a fault-tolerant design

Start with at least two runner managers that use the same runner tags to create a fault-tolerant design and prevent runner manager host failures.

For example, on GitLab.com, multiple runner managers are configured for

hosted runners on Linux.

Each runner manager has the tag

`saas-linux-small-amd64`.

Use observability and runner fleet metrics when you adjust autoscaling parameters to balance efficiency and performance for your organization’s CI/CD workloads.

## Configure runner autoscaling executors

After you configure the runner manager, configure the executors specific to autoscaling:

You should use the Instance and Docker Autoscaling executors, as these comprise the technology that replaces the Docker Machine autoscaler.

### 4. GitLab CI CD automation (Docker, Kubernetes, Terraform, and more…)

**URL:** https://www.youtube.com/watch?v=zBrP8MzA5y0

've made a full tutorial about this. Of course, you will find a link to it in the description. So, check that out. And all you have to do to simply enable GitLab CI/CD in all of your projects is create
{ts:382} agitabi.l file where you can add all of your instructions and settings and then find or create some GitLab runners for your projects. Now that's the next concept I have to explain. What the hell is a runner? Well, runners are simply agents that executes the task that you have defined in the CI/CD pipeline. So
{ts:402} this is where the code validation, the testing or the deployment process are actually running on and a runner can be anything from a simple Linux, Windows or Mac OS machine to a virtual machine running on a hypervisor like Proxmox or you can even deploy a GitLab runner in a docker container. So the way how you
{ts:421} deploy this GitLab runner is completely up to you. You can even deploy a fleet of different GitLab runners as many as you need, which is really important because some of the programs or automation pipelines that you want to run won't work on every environment and every operating system or technology. Of course, I just give you a very basic example. when you want to build a docker... {ts:443} container image automatically from your source code in the git repository that doesn't really work so great when the runner itself is also running in the docker container so this is also called docker in docker and it really doesn't have a great performance and so on so that's where you might want to install a separate runner just for building docker
{ts:462} images and install this on a virtual machine or if you're going to build container images for the ARM infrastructure it doesn't work so well on an x8 86 architecture. So you might run another GitLab runner on a Raspberry Pi for example for faster building ARM images. So these are some usual type of
{ts:482} workflows where you might want to control multiple runners and use tags in your automation pipelines to specifically use that infrastructure that you need for this automation pipeline. But we will go through the pipelines in a second here. Just to simplify this tutorial, I will only show you how to deploy a GitLab runner in a
{ts:500} Docker compos project. That's what I'm using in my home lab as well. But just keep in mind that it doesn't necessarily have to be the preferred deployment for everything and there are different possibilities on how you can set up a GitLab runner. Adjust that depending on the environment that you want to use it for. All right, so let... {ts:558} can register and create new runners. It's very simple. You just click on new instance runner and then you can give this runner specific tag. So again, the tags can be used in the automation pipeline to define which runner to use for what type of task. If you don't want to use tags and you just use this runner for all of your jobs, you can also click
{ts:576} on run untag jobs. There are also some other optional configurations. If you only want to use that runner in protected branches only. But usually you don't need to configure anything else here. Just click on create runner. Now you can choose where you want to install this. If you want to install this on Linux, Mac or Windows, Google Cloud, or
{ts:594} maybe you want to use containers like Docker or Kubernetes. So below you find instructions on how to do that. But of course you probably know um I've created a boiler plate for adding a new GitLab runner using Docker Compose. So therefore, I just go to my Git repository. So here I'm collecting all of the Docker Compos templates for all
{ts:614} of my videos and projects. And here you should see a new folder that is called GitLab Runner. So let... 's open a new terminal connection to one of my test servers here and create a new directory called GitLab Runner. Let's CD into this and open it in VS Code. Let's go into the project directory and let's create the compos.l file. And I also want to
{ts:636} create a config directory for the config file. So let's also grab that here that is written in toml by the way. So I think now we should go through some of the configuration settings in here. First let's start with the docker compose file. So that's very simple. It
{ts:653} just deploys the latest image of the Alpine uh gitlab runner. I also want to give it a container name. Just call it gitlab runner one. I think that's fine. And then of course we need to mount the config autotoml file into the containers file system where the runner process can
{ts:669} find it. And what we also need to do is we need to pass in the docker socket. So you might wonder why the heck do we need the docker socket? Well the process is how it runs. The GitLab runner itself will run in a Docker container. But if
{ts:684} you start a new automation process, it will spawn a new Docker container with a temporary process where all of the automation steps are running and then afterward it deletes it. So this is done by the configuration setting here in the config file executor docker. So there... {ts:1105} git repository? By default, these automation pipelines will always run when you push or merge code. There are rules where you can define. So only when you merge or push code to a specific branch, this specific script should run... 's do some practical stuff with it because we have a compost file in this project here that will spawn a new enginex container. Yeah. And it has a config file and an enginex config and
{ts:1347} an HTML content like test website. And maybe we want to use Gitlabci to automatically deploy this compos project to one of my testing servers so that I don't need to take care of logging into the server pulling down the latest version from the updated repository and
{ts:1366} deploying this because one of the processes that I really often use is I usually don't use the latest image tags. I have a specific version of the image that I want to use and whenever my git repository updates with the new image version, the natural process is that I would have to log into my testing server, pull down the latest image and
{ts:1384} restart the container with the new image. And I'm using GitLab CI to automate this deployment for me. So let's try to replicate this with this test project here and deploy the engineext um compose project on my testing server. All right. So what we need to do is we can just leave the test script stage in here. I think it's not
{ts:1406} going to hurt us. But in a new deployment stage, we will define a new command. So what we need for this, we need a little more preparation here because um this is just invoking a simple test script. But of course if we want to do something useful and deploy a docker container we have to copy the... 'm using this is that I only execute this deploy command if the commit branch is main. So when I'm doing some testing or
{ts:2129} I push it to a testing branch, this of course should not deploy it on my production infrastructure. It should only deploy to production when I push or commit something to the main branch. Yeah. And that's how I change the rules. And what I also found out is sometimes I have multiple deployments defined in a git repository and I only want to run
{ts:2148} the deployment when something changes in that specific compos file. This is how you can also define it in the rules. You can say if the commit branch is main and the commit changes this compos file only then the changes have to be applied to
{ts:2165} the infrastructure and the same I'm doing it for the homelab configuration. So if the if anything in the config folder changes this automation pipeline will copy the new configuration to the remote server. So what I can do is I never need to log into my remote Lux machine. I can just change the stuff in
{ts:2184} the Git repository and then it's automatically checked and verified and deployed. But I also have uh done other cool things. So example, if you go to home lab here and let... 's the IP address that I
{ts:2345} got. Oh, I also added another test entry before. I think this is just so cool and it saves you a lot of time. Again, if I want this to be removed, yeah, remove it. And I'm done. I don't have to take care if uh the DNS server is updated. The automation pipeline is doing that entirely in the background for me. So
{ts:2364} these are just a few test examples on how I'm using GitLab CI/CD to automate anything in my infrastructure that is somehow tied to a Git repository. Of course, you can add many more things. Adding third party applications, adding APIs, using CI pipelines to invoke web hooks or create a sophisticated build
{ts:2384} process for your application and code project. But I hope as I I think most of you guys probably are not directly working in software development and more working in system administration maybe devops or networking. It it gave you some better understanding and some practical use cases in the scope of
{ts:2402} automated service deployments or provisioning infrastructure that are more relatable to a CIS admin job or something like this. And if you're up for more content then make sure to hit the like and subscribe button. A big thanks goes out to all of my supporters on YouTube and Patreon. So, thank you guys so much. You make all these free

### 5. GitLab Runner Autoscaling

**URL:** https://docs.gitlab.com/runner/runner_autoscale/

# GitLab Runner Autoscaling

- Tier: Free, Premium, Ultimate

- Offering: GitLab.com, GitLab Self-Managed, GitLab Dedicated

You can use GitLab Runner autoscaling to automatically scale the runner on public cloud instances. When you configure a runner to use autoscaler, you can handle increased CI/CD job loads by running multiple jobs simultaneously on your cloud infrastructure.

In addition to the autoscaling options for public cloud instances, you can use the following container orchestration solutions for hosting and scaling a runner fleet.

- Red Hat OpenShift Kubernetes clusters

- Kubernetes clusters: AWS EKS, Azure, on-premise

- Amazon Elastic Container Services clusters on AWS Fargate... ## Configure the runner manager

You must configure the runner manager to use GitLab Runner Autoscaling, both the Docker Machine Autoscaling solution and the GitLab Runner Autoscaler.

The runner manager is a type of runner that creates multiple runners for autoscaling. It continuously polls GitLab for jobs and interacts with the public cloud infrastructure to create a new instance to execute jobs. The runner manager must run on a host machine that has GitLab Runner installed. Choose a distribution that Docker and GitLab Runner supports, like Ubuntu, Debian, CentOS, or RHEL.

- Create an instance to host the runner manager. This

**must not**be a spot instance (AWS), or spot virtual machine (GCP, Azure).

- Install GitLab Runner on the instance.

- Add the cloud provider credentials to the Runner Manager host machine.

You can host the runner manager in a container. For GitLab-hosted runners, the runner manager is hosted on a virtual machine instance.

### Example credentials configuration for GitLab Runner Docker Machine Autoscaling

This snippet is in the

`runners.machine` section of the

`config.toml` file.

```

[runners.machine]

IdleCount = 1

IdleTime = 1800

MaxBuilds = 10

MachineDriver = "amazonec2"

MachineName = "gitlab-docker-machine-%s"

MachineOptions = [

"amazonec2-access-key=XXXX",

"amazonec2-secret-key=XXXX",

"amazonec2-region=eu-central-1",

"amazonec2-vpc-id=vpc-xxxxx",

"amazonec2-subnet-id=subnet-xxxxx",

"amazonec2-zone=x",

"amazonec2-use-private-address=true",

"amazonec2-security-group=xxxxx",



```

The credentials file is optional. You can use an AWS Identity and Access Management (IAM) instance profile for the runner manager in the AWS environment. If you do not want to host the runner manager in AWS, you can use the credentials file.... ## Implement a fault-tolerant design

Start with at least two runner managers that use the same runner tags to create a fault-tolerant design and prevent runner manager host failures.

For example, on GitLab.com, multiple runner managers are configured for

hosted runners on Linux.

Each runner manager has the tag

`saas-linux-small-amd64`.

Use observability and runner fleet metrics when you adjust autoscaling parameters to balance efficiency and performance for your organization’s CI/CD workloads.

## Configure runner autoscaling executors

After you configure the runner manager, configure the executors specific to autoscaling:

You should use the Instance and Docker Autoscaling executors, as these comprise the technology that replaces the Docker Machine autoscaler.

## Metadata

```json
{
  "planId": "plan_34",
  "executionTime": 44575,
  "replanned": false
}
```

## Reasoning Insights

- Query complexity: high (1.90)
- Detected domains: ai, recent
- Temporal focus: specific timeframe
- Using advanced heuristic analysis

**Confidence:** 85.0%

## Planning Log

```
🎯 GOAP Planning & Execution Log
================================
🧠 Strange Loop Reasoning:
  • Query complexity: high (1.90)
  • Detected domains: ai, recent
  • Temporal focus: specific timeframe
  • Using advanced heuristic analysis
  • Confidence: 85.0%

📋 Plan Execution Summary:
  • Steps executed: 4
  • Success: Yes
  • Replanned: No
```

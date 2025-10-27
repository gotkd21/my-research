# Search Results

**Query:** GitHub Enterprise Cloud Jira integration costs licensing 2024 2025 TCO total cost ownership
**Date:** 2025-10-27T14:39:21.710Z

## Answer

To understand the total cost of ownership (TCO) for integrating GitHub Enterprise Cloud with Jira, we need to consider several components: Jira pricing, GitHub Enterprise Cloud costs, and any additional integration costs.

## Jira Pricing

Jira offers several pricing plans for its cloud version, which are relevant for integrating with GitHub Enterprise Cloud:

- **Free Plan**: Suitable for small teams with up to 10 users, offering basic features like project management and Kanban boards[1].
- **Standard Plan**: Starts at $8.60 per user/month, offering advanced permissions and AI features[1][6].
- **Premium Plan**: Starts at $17 per user/month, providing advanced planning features and a sandbox environment[1][6].
- **Enterprise Plan**: Custom pricing with advanced analytics and multi-site support[1][6].

For large organizations, Jira Data Center is an option, starting at $51,000 annually for 500 users[1].

## GitHub Enterprise Cloud Pricing

GitHub Enterprise Cloud pricing is based on user licensing, with a list price of $21 per user/month. Additionally, there are metered costs for features like GitHub Actions, Packages, and Codespaces[5].

## Integration Costs

### Atlassian's GitHub for Jira App

This native integration is free and allows linking GitHub repositories with Jira, providing features like smart commits and development information visibility[3][9]. There are no additional costs for using this integration.

### Unito Integration

Unito offers a deeper integration with two-way syncing between Jira and GitHub Enterprise. Pricing for Unito is not explicitly mentioned in the search results, but it typically involves a subscription model based on the number of users or projects[9].

### Git Integration for Jira

This app offers more comprehensive integration features, including support for up to 10,000 repositories. Pricing is based on the number of users in your Jira instance, but specific costs are not detailed in the search results[2][4].

## Total Cost of Ownership (TCO)

The TCO for integrating GitHub Enterprise Cloud with Jira includes:

1. **Jira Subscription Costs**: Depending on the chosen plan (Standard, Premium, or Enterprise)[1][6].
2. **GitHub Enterprise Cloud Costs**: User licensing and any metered feature costs.
3. **Integration Costs**: If using third-party integrations like Unito or Git Integration for Jira, these costs will apply[9][2].

Overall, the TCO will vary based on the size of your team, the complexity of your integration needs, and whether you opt for additional third-party integrations. 

For a precise estimate, it's advisable to use Atlassian's pricing calculator for Jira and GitHub's pricing calculator for Enterprise Cloud, considering any additional integration costs based on your specific requirements[4][5].

## Citations

### 1. Integrate Jira Data Center with GitHub Enterprise Cloud

**URL:** https://www.youtube.com/watch?v=aOQlwNCnMo4

## Mickey Gousset
##### Mar 18, 2024 (0:15:52)
Something I encounter over and over are customers who want to integrate Jira Data Center (self-hosted) with GitHub Enterprise Cloud (GHEC) or Enterprise Managed Users (EMU).   In most of those cases, their Jira instance is behind a firewall and is not externally accessible.

For that, you need to use the Jira DVCS connector.  This video is going to show you how to set up and use the integration between Jira Data Center and GHEC, specifically when the Jira is not externally accessible.

============================================================

🌐 FIND ME
👉 Blog: https://mickeygousset.com
👉 GitHub: https://github.com/mickeygousset
👉 Twitter:  https://twitter.com/mickey_gousset

============================================================

🎶 AUDIO
https://www.youtube.com/watch?v=ZJQQ5G4dF1I&t=0s... {ts:2} [Music] okay no guarantee the dog behind me is
{ts:18} going to be quiet but we're going to give this a shot so the first thing we need to do when we're creating
{ts:23} integration between jured Data Center and get up inprise cloud is we need an ooth app now the Jura documentation will
{ts:32} tell you to use an oath app that's tied to a user I prefer to do it at the organization level so here we are in my
{ts:39} organization devop Elis and if I go to settings and I scroll down and I go to developer settings and I go to oath
{ts:49} apps this is where I can create a new oth application so what I'll do is Click
{ts:58} register an application and I need to give this application a name and so we'll just call this Jura
{ts:70} integration now you need to specify a homepage URL and a authorization callback URL now in this scenario my
{ts:79} data center is on Prem it's not available and it has it's not externally available so I can't web hook back into
{ts:85} it I can't access it directly from GitHub Enterprise Cloud however you still need to enter the base URL of your... {ts:93} jira instance in these two so if we come back over here to my jir instance and I go
{ts:101} to settings system and let me authenticate then we can see that my
{ts:115} base URL for this case is just Local Host colon 8080 so we'll copy that we'll come back
{ts:124} over to my oath application and we'll paste that in and I'm going to click register
{ts:133} application now this creates the application but we're not quite done yet because we while we have a client ID we
{ts:140} also need a client secret so I am going to click generate new client secret and and authenticate
{ts:158} again and you can see that it generates me a secret now that Secret's going to disappear as soon as
{ts:168} I move off this page or do anything off of this page so what I need to do is I'm going to copy
{ts:176} that so we'll click the little copy here and then let's go open
{ts:185} up some place to put it give me one second that way I won't lose it everything's running slow on my
{ts:199} system today that's okay all right so we... 're going to need that client secret and we're going to
{ts:207} need this client ID so I'm going to put those off somewhere safe where I can access them later and yes I'm going to
{ts:214} rotate them before I put this video up so with that client secret and with
{ts:222} that client ID I am now ready to go to the jira side and start doing some things so if we come back over to
{ts:232} jira I need to go to the administration settings and I need to go to Applications
{ts:241} let's see if we can blow this up a little bit and go to dvcs
{ts:248} accounts now under dvcs accounts I will click link an account and this is where I could link
{ts:255} to bitbucket I could link to gitlab and I have two options for linking to GitHub one is just GitHub and one says GitHub
{ts:263} Enterprise GitHub Enterprise is actually used for linking to GitHub Enterprise server if you're running a server
{ts:270} version of GitHub so what we want instead is just GitHub because we're going to be
{ts:279} linking to GitHub Cloud so I like to call it the same thing as my... {ts:287} organization and then here you can see I need to give it a client ID so I'll put the client ID in and I
{ts:298} need to give it come on catch up with me I need to give it the client
{ts:309} secret you'll notice I'm going to tell it to automatically add any new repositories I create to this and I'm
{ts:316} going to enable Smart commits and I will click add now the key here is you need to be logged in to
{ts:324} GitHub in a separate tab before you click that add button because it's going to bring me over here to authorized
{ts:332} stuff all right so all this looks great so what I'm do is just going to scroll to the bottom and I'm going to click
{ts:340} authorize devop Elis and you'll notice it's going to redirect me back to my jir at this point it starts trying to
{ts:350} sync the repositories over so it's going to my organization and it's syncing over all the repositories from my devop
{ts:357} zelvis organization you'll also notice that it's trying to set up web hooks now if my jur was externally accessible I
{ts:365} would be able to have web hooks in GitHub that when I do a push or I create a pull request it triggers automatically... {ts:453} point I have linked Chira and GitHub so what does that get me well
{ts:463} that gets you the ability to use what's called smart commits now what jir is going to do by
{ts:468} default is every 60 minutes it's going to pull GitHub and pull over any changes and look for any smart commits that
{ts:475} you've added and is going to then um update J appropriately you can also change that to be a smaller setting but
{ts:484} be careful because by changing that to be less than 60 Minutes you might run into API rate limits so be
{ts:492} careful you can also run it the sync manually whenever you want to so what we're going to do is we're going to go
{ts:499} to that my shuttle app or that my shuttle repository here we go and let's go find our
{ts:506} readme and let's make a change to the readme now before I do that let's go find a
{ts:514} work item that we want to work with so I've got a project in here called scrum and the project is called scrum
{ts:521} and you'll notice that the um top level slug for it is also called scrum so let... 'm going to say create pull request now if I go back over to
{ts:625} jira this thing has to run every 60 minutes in order for before it would update so what I'm going to do is go to
{ts:636} dvcs accounts I'll go into this connection that I created I will go to my shuttle
{ts:644} and you'll notice there's a little click to sync repository button I'm just going to manually sync this
{ts:655} repository you can see it just finished sinking and if we go now back to our projects and back to
{ts:664} scrum and we go to scrum five you can now see over here on the right hand side we have a commit that's
{ts:673} been linked we have a poll request that's been linked and we have a branch if we click the commit it gives us... {ts:897} integrating jira data data center on Prim with GitHub Enterprise cloud or Enterprise managed
{ts:905} users remember this scenario was your jir is not externally accessible if your jir was externally accessible then you
{ts:913} could come into your repository and ADD web hooks to where when I made that commit it automatically updates jir
{ts:921} versus having to wait for jir to [Music] pull
{ts:930} [Music] [Music]

### 2. Integrate Jira Data Center with GitHub Enterprise Cloud

**URL:** https://www.youtube.com/watch?v=aOQlwNCnMo4

## Mickey Gousset
##### Mar 18, 2024 (0:15:52)
Something I encounter over and over are customers who want to integrate Jira Data Center (self-hosted) with GitHub Enterprise Cloud (GHEC) or Enterprise Managed Users (EMU).   In most of those cases, their Jira instance is behind a firewall and is not externally accessible.

For that, you need to use the Jira DVCS connector.  This video is going to show you how to set up and use the integration between Jira Data Center and GHEC, specifically when the Jira is not externally accessible.

============================================================

🌐 FIND ME
👉 Blog: https://mickeygousset.com
👉 GitHub: https://github.com/mickeygousset
👉 Twitter:  https://twitter.com/mickey_gousset

============================================================

🎶 AUDIO
https://www.youtube.com/watch?v=ZJQQ5G4dF1I&t=0s... {ts:2} [Music] okay no guarantee the dog behind me is
{ts:18} going to be quiet but we're going to give this a shot so the first thing we need to do when we're creating
{ts:23} integration between jured Data Center and get up inprise cloud is we need an ooth app now the Jura documentation will
{ts:32} tell you to use an oath app that's tied to a user I prefer to do it at the organization level so here we are in my
{ts:39} organization devop Elis and if I go to settings and I scroll down and I go to developer settings and I go to oath
{ts:49} apps this is where I can create a new oth application so what I'll do is Click
{ts:58} register an application and I need to give this application a name and so we'll just call this Jura
{ts:70} integration now you need to specify a homepage URL and a authorization callback URL now in this scenario my
{ts:79} data center is on Prem it's not available and it has it's not externally available so I can't web hook back into
{ts:85} it I can't access it directly from GitHub Enterprise Cloud however you still need to enter the base URL of your... {ts:93} jira instance in these two so if we come back over here to my jir instance and I go
{ts:101} to settings system and let me authenticate then we can see that my
{ts:115} base URL for this case is just Local Host colon 8080 so we'll copy that we'll come back
{ts:124} over to my oath application and we'll paste that in and I'm going to click register
{ts:133} application now this creates the application but we're not quite done yet because we while we have a client ID we
{ts:140} also need a client secret so I am going to click generate new client secret and and authenticate
{ts:158} again and you can see that it generates me a secret now that Secret's going to disappear as soon as
{ts:168} I move off this page or do anything off of this page so what I need to do is I'm going to copy
{ts:176} that so we'll click the little copy here and then let's go open
{ts:185} up some place to put it give me one second that way I won't lose it everything's running slow on my
{ts:199} system today that's okay all right so we... 're going to need that client secret and we're going to
{ts:207} need this client ID so I'm going to put those off somewhere safe where I can access them later and yes I'm going to
{ts:214} rotate them before I put this video up so with that client secret and with
{ts:222} that client ID I am now ready to go to the jira side and start doing some things so if we come back over to
{ts:232} jira I need to go to the administration settings and I need to go to Applications
{ts:241} let's see if we can blow this up a little bit and go to dvcs
{ts:248} accounts now under dvcs accounts I will click link an account and this is where I could link
{ts:255} to bitbucket I could link to gitlab and I have two options for linking to GitHub one is just GitHub and one says GitHub
{ts:263} Enterprise GitHub Enterprise is actually used for linking to GitHub Enterprise server if you're running a server
{ts:270} version of GitHub so what we want instead is just GitHub because we're going to be
{ts:279} linking to GitHub Cloud so I like to call it the same thing as my... {ts:287} organization and then here you can see I need to give it a client ID so I'll put the client ID in and I
{ts:298} need to give it come on catch up with me I need to give it the client
{ts:309} secret you'll notice I'm going to tell it to automatically add any new repositories I create to this and I'm
{ts:316} going to enable Smart commits and I will click add now the key here is you need to be logged in to
{ts:324} GitHub in a separate tab before you click that add button because it's going to bring me over here to authorized
{ts:332} stuff all right so all this looks great so what I'm do is just going to scroll to the bottom and I'm going to click
{ts:340} authorize devop Elis and you'll notice it's going to redirect me back to my jir at this point it starts trying to
{ts:350} sync the repositories over so it's going to my organization and it's syncing over all the repositories from my devop
{ts:357} zelvis organization you'll also notice that it's trying to set up web hooks now if my jur was externally accessible I
{ts:365} would be able to have web hooks in GitHub that when I do a push or I create a pull request it triggers automatically... {ts:453} point I have linked Chira and GitHub so what does that get me well
{ts:463} that gets you the ability to use what's called smart commits now what jir is going to do by
{ts:468} default is every 60 minutes it's going to pull GitHub and pull over any changes and look for any smart commits that
{ts:475} you've added and is going to then um update J appropriately you can also change that to be a smaller setting but
{ts:484} be careful because by changing that to be less than 60 Minutes you might run into API rate limits so be
{ts:492} careful you can also run it the sync manually whenever you want to so what we're going to do is we're going to go
{ts:499} to that my shuttle app or that my shuttle repository here we go and let's go find our
{ts:506} readme and let's make a change to the readme now before I do that let's go find a
{ts:514} work item that we want to work with so I've got a project in here called scrum and the project is called scrum
{ts:521} and you'll notice that the um top level slug for it is also called scrum so let... 'm going to say create pull request now if I go back over to
{ts:625} jira this thing has to run every 60 minutes in order for before it would update so what I'm going to do is go to
{ts:636} dvcs accounts I'll go into this connection that I created I will go to my shuttle
{ts:644} and you'll notice there's a little click to sync repository button I'm just going to manually sync this
{ts:655} repository you can see it just finished sinking and if we go now back to our projects and back to
{ts:664} scrum and we go to scrum five you can now see over here on the right hand side we have a commit that's
{ts:673} been linked we have a poll request that's been linked and we have a branch if we click the commit it gives us... {ts:897} integrating jira data data center on Prim with GitHub Enterprise cloud or Enterprise managed
{ts:905} users remember this scenario was your jir is not externally accessible if your jir was externally accessible then you
{ts:913} could come into your repository and ADD web hooks to where when I made that commit it automatically updates jir
{ts:921} versus having to wait for jir to [Music] pull
{ts:930} [Music] [Music]

### 3. Connect GitHub Cloud to Jira - Atlassian Support

**URL:** https://support.atlassian.com/jira-cloud-administration/docs/integrate-with-github/

# Connect GitHub Cloud to Jira

These instructions are for connecting

**GitHub Cloud **or **GitHub Enterprise Cloud** to . Show me how to connect GitHub Enterprise Server

You can connect GitHub to Jira using the GitHub for Atlassian app. The GitHub for Atlassian app has a unified connector that integrates and shares your GitHub development and security activities with Atlassian Teamwork Graph, enabling data use in Jira and across your Atlassian apps.

When you connect a GitHub Cloud organization to , your team can link their development activity to work items. This lets you track branches, commits, and pull requests in the context of your Jira work items, on your Jira board, in the releases feature, and more.

## Before you begin

To install and set up the GitHub for Atlassian app, you need:

Site administrator permission for your site.

Organization owner permission for your GitHub organization.

For some organizations, the task of connecting GitHub to might involve multiple team members:

A site admin will install the GitHub for Atlassian app.

A GitHub organization owner will connect a GitHub organization to your site.

## Install the GitHub for Atlassian app

In , select

**Apps**, then select **Explore more apps**.

Search for

**GitHub for Atlassian**, then select it from the results.

Select

**Get app**, then **Get it now**.... ## Connect a GitHub organization

After the GitHub for Atlassian app is installed, select

**Get started**. If the app is already installed on your site, you can find this section by selecting **Apps**, then **Manage your apps**, **GitHub for Atlassian**.

Select

**Continue**.

Select

**GitHub Cloud**, then **Next**.

Enter your GitHub username and password, then

**Sign in**.

Find the organization you want to connect to .

If your organization is not listed, first add the Jira app to a new Github organization before continuing with the steps listed in this section.

If you find your organization, select

**Connect**.

You’ll have the

**Connect**button only if you’re the owner of the GitHub organization.

If you don’t have the

**Connect**button, you’ll need to request a GitHub organization owner to connect the organization for you.

Select

**Send them a link and ask them to connect**.

Copy the message and URL from the

**Send a link to an organization owner**dialog that opens and send them to the GitHub organization owner for approval.

The GitHub organization owner can use the link to sign in and connect the organization to Jira.

Once the GitHub organization owner connects the organization, verify that it is connected to Jira.

In Jira, select

**Apps**, then select **Manage your apps**.

Select

**GitHub for Atlassian**and verify that the newly connected organization is listed on the page.

To check your permissions for a GitHub organization, open your GitHub organization settings and look for your permission level next to the organization name. Organization owners can review and accept permission requests from in your organization settings. More about required permissions for GitHub for Atlassian... ## Add the app to a new GitHub organization

If no organizations are available to connect to , you’ll need to install the Jira app on a new GitHub organization.

From step five in the instructions to connect a GitHub organization above,

**Select an organization in GitHub.**

The GitHub site will open in a new tab and show a list of all the organizations available in your GitHub account. Select the organization you want to connect to .

If the organization is not shown on the list, it means you’re not a member of that organization. Contact the GitHub organization owner to invite you to the organization.

Choose the repositories you want to give access to by selecting either

**All repositories**or **Only select repositories**.

Select

**Install**and follow the steps to complete the installation. You’ll see the option to install only if you’re the owner of the GitHub organization.

If you’re not the organization owner, select

**Request**to send an email to the organization owner.

The GitHub organization owner can complete the installation of the Jira app in the new organization:

In the request email, select the

**request review page**link.

In GitHub, select

**Approve & Install**.

Now, your new organization should be available to connect to . Follow the steps in Connect a GitHub organization to complete its connection to .... ## Connect a new GitHub repository

If you selected

**All repositories** when you connected a GitHub organization, will be able to access all the repositories in that organization, including any new repositories you create.

If you selected

**Only select repositories**, any new repositories you create won’t be added automatically. Here’s how to add them:

In , select

**Apps**, then select **Manage apps**.

In the sidebar, under

**GitHub for Jira**, select **Configure.**

Find the organization that contains the repo you want to add, and select the three-dot menu (

**…**) to view available actions.

Select

**Configure**.

A new tab will open with your GitHub organization settings. Under

**Repository access**, select the dropdown **Select repositories**.

Select the repository you want to connect, then

**Save.**

If you use IP allowlists in your GitHub organization, you might have problems using GitHub for Atlassian, even if the correct IP addresses are in your IP allowlist. Here’s the workaround: How to update your GitHub IP allowlist configuration

Still need help?

__Contact our support team__

## Link your development information to work items

To link branches, commits, and pull requests to , your team must include keys in their development actions.

Find the key for the work item you want to link to, for example “JRA-123”. You can find the key in several places in :

• On the board, keys appear at the bottom of a card.

• On the work item’s details, keys appear in the navigation at the top of the page.

Check out a new branch in your repo, using the key in the branch name. For example,

`git checkout -b JRA-123-<branch-name>`.

When committing changes to your branch, use the key in your commit message to link those commits to the development panel in your work item. For example,

`git commit -m "JRA-123 <summary of commit>"`.

When you create a pull request, use the key in the pull request title.

After you push your branch, you’ll see development information in your work item.

**How to use the GitHub for Atlassian app**

Was this helpful?

### 4. Integrate Jira Data Center with GitHub Enterprise Cloud

**URL:** https://www.youtube.com/watch?v=aOQlwNCnMo4

## Mickey Gousset
##### Mar 18, 2024 (0:15:52)
Something I encounter over and over are customers who want to integrate Jira Data Center (self-hosted) with GitHub Enterprise Cloud (GHEC) or Enterprise Managed Users (EMU).   In most of those cases, their Jira instance is behind a firewall and is not externally accessible.

For that, you need to use the Jira DVCS connector.  This video is going to show you how to set up and use the integration between Jira Data Center and GHEC, specifically when the Jira is not externally accessible.

============================================================

🌐 FIND ME
👉 Blog: https://mickeygousset.com
👉 GitHub: https://github.com/mickeygousset
👉 Twitter:  https://twitter.com/mickey_gousset

============================================================

🎶 AUDIO
https://www.youtube.com/watch?v=ZJQQ5G4dF1I&t=0s... {ts:2} [Music] okay no guarantee the dog behind me is
{ts:18} going to be quiet but we're going to give this a shot so the first thing we need to do when we're creating
{ts:23} integration between jured Data Center and get up inprise cloud is we need an ooth app now the Jura documentation will
{ts:32} tell you to use an oath app that's tied to a user I prefer to do it at the organization level so here we are in my
{ts:39} organization devop Elis and if I go to settings and I scroll down and I go to developer settings and I go to oath
{ts:49} apps this is where I can create a new oth application so what I'll do is Click
{ts:58} register an application and I need to give this application a name and so we'll just call this Jura
{ts:70} integration now you need to specify a homepage URL and a authorization callback URL now in this scenario my
{ts:79} data center is on Prem it's not available and it has it's not externally available so I can't web hook back into
{ts:85} it I can't access it directly from GitHub Enterprise Cloud however you still need to enter the base URL of your... {ts:93} jira instance in these two so if we come back over here to my jir instance and I go
{ts:101} to settings system and let me authenticate then we can see that my
{ts:115} base URL for this case is just Local Host colon 8080 so we'll copy that we'll come back
{ts:124} over to my oath application and we'll paste that in and I'm going to click register
{ts:133} application now this creates the application but we're not quite done yet because we while we have a client ID we
{ts:140} also need a client secret so I am going to click generate new client secret and and authenticate
{ts:158} again and you can see that it generates me a secret now that Secret's going to disappear as soon as
{ts:168} I move off this page or do anything off of this page so what I need to do is I'm going to copy
{ts:176} that so we'll click the little copy here and then let's go open
{ts:185} up some place to put it give me one second that way I won't lose it everything's running slow on my
{ts:199} system today that's okay all right so we... 're going to need that client secret and we're going to
{ts:207} need this client ID so I'm going to put those off somewhere safe where I can access them later and yes I'm going to
{ts:214} rotate them before I put this video up so with that client secret and with
{ts:222} that client ID I am now ready to go to the jira side and start doing some things so if we come back over to
{ts:232} jira I need to go to the administration settings and I need to go to Applications
{ts:241} let's see if we can blow this up a little bit and go to dvcs
{ts:248} accounts now under dvcs accounts I will click link an account and this is where I could link
{ts:255} to bitbucket I could link to gitlab and I have two options for linking to GitHub one is just GitHub and one says GitHub
{ts:263} Enterprise GitHub Enterprise is actually used for linking to GitHub Enterprise server if you're running a server
{ts:270} version of GitHub so what we want instead is just GitHub because we're going to be
{ts:279} linking to GitHub Cloud so I like to call it the same thing as my... {ts:287} organization and then here you can see I need to give it a client ID so I'll put the client ID in and I
{ts:298} need to give it come on catch up with me I need to give it the client
{ts:309} secret you'll notice I'm going to tell it to automatically add any new repositories I create to this and I'm
{ts:316} going to enable Smart commits and I will click add now the key here is you need to be logged in to
{ts:324} GitHub in a separate tab before you click that add button because it's going to bring me over here to authorized
{ts:332} stuff all right so all this looks great so what I'm do is just going to scroll to the bottom and I'm going to click
{ts:340} authorize devop Elis and you'll notice it's going to redirect me back to my jir at this point it starts trying to
{ts:350} sync the repositories over so it's going to my organization and it's syncing over all the repositories from my devop
{ts:357} zelvis organization you'll also notice that it's trying to set up web hooks now if my jur was externally accessible I
{ts:365} would be able to have web hooks in GitHub that when I do a push or I create a pull request it triggers automatically... {ts:453} point I have linked Chira and GitHub so what does that get me well
{ts:463} that gets you the ability to use what's called smart commits now what jir is going to do by
{ts:468} default is every 60 minutes it's going to pull GitHub and pull over any changes and look for any smart commits that
{ts:475} you've added and is going to then um update J appropriately you can also change that to be a smaller setting but
{ts:484} be careful because by changing that to be less than 60 Minutes you might run into API rate limits so be
{ts:492} careful you can also run it the sync manually whenever you want to so what we're going to do is we're going to go
{ts:499} to that my shuttle app or that my shuttle repository here we go and let's go find our
{ts:506} readme and let's make a change to the readme now before I do that let's go find a
{ts:514} work item that we want to work with so I've got a project in here called scrum and the project is called scrum
{ts:521} and you'll notice that the um top level slug for it is also called scrum so let... 'm going to say create pull request now if I go back over to
{ts:625} jira this thing has to run every 60 minutes in order for before it would update so what I'm going to do is go to
{ts:636} dvcs accounts I'll go into this connection that I created I will go to my shuttle
{ts:644} and you'll notice there's a little click to sync repository button I'm just going to manually sync this
{ts:655} repository you can see it just finished sinking and if we go now back to our projects and back to
{ts:664} scrum and we go to scrum five you can now see over here on the right hand side we have a commit that's
{ts:673} been linked we have a poll request that's been linked and we have a branch if we click the commit it gives us... {ts:897} integrating jira data data center on Prim with GitHub Enterprise cloud or Enterprise managed
{ts:905} users remember this scenario was your jir is not externally accessible if your jir was externally accessible then you
{ts:913} could come into your repository and ADD web hooks to where when I made that commit it automatically updates jir
{ts:921} versus having to wait for jir to [Music] pull
{ts:930} [Music] [Music]

### 5. Connect GitHub Cloud to Jira - Atlassian Support

**URL:** https://support.atlassian.com/jira-cloud-administration/docs/integrate-with-github/

# Connect GitHub Cloud to Jira

These instructions are for connecting

**GitHub Cloud **or **GitHub Enterprise Cloud** to . Show me how to connect GitHub Enterprise Server

You can connect GitHub to Jira using the GitHub for Atlassian app. The GitHub for Atlassian app has a unified connector that integrates and shares your GitHub development and security activities with Atlassian Teamwork Graph, enabling data use in Jira and across your Atlassian apps.

When you connect a GitHub Cloud organization to , your team can link their development activity to work items. This lets you track branches, commits, and pull requests in the context of your Jira work items, on your Jira board, in the releases feature, and more.

## Before you begin

To install and set up the GitHub for Atlassian app, you need:

Site administrator permission for your site.

Organization owner permission for your GitHub organization.

For some organizations, the task of connecting GitHub to might involve multiple team members:

A site admin will install the GitHub for Atlassian app.

A GitHub organization owner will connect a GitHub organization to your site.

## Install the GitHub for Atlassian app

In , select

**Apps**, then select **Explore more apps**.

Search for

**GitHub for Atlassian**, then select it from the results.

Select

**Get app**, then **Get it now**.... ## Connect a GitHub organization

After the GitHub for Atlassian app is installed, select

**Get started**. If the app is already installed on your site, you can find this section by selecting **Apps**, then **Manage your apps**, **GitHub for Atlassian**.

Select

**Continue**.

Select

**GitHub Cloud**, then **Next**.

Enter your GitHub username and password, then

**Sign in**.

Find the organization you want to connect to .

If your organization is not listed, first add the Jira app to a new Github organization before continuing with the steps listed in this section.

If you find your organization, select

**Connect**.

You’ll have the

**Connect**button only if you’re the owner of the GitHub organization.

If you don’t have the

**Connect**button, you’ll need to request a GitHub organization owner to connect the organization for you.

Select

**Send them a link and ask them to connect**.

Copy the message and URL from the

**Send a link to an organization owner**dialog that opens and send them to the GitHub organization owner for approval.

The GitHub organization owner can use the link to sign in and connect the organization to Jira.

Once the GitHub organization owner connects the organization, verify that it is connected to Jira.

In Jira, select

**Apps**, then select **Manage your apps**.

Select

**GitHub for Atlassian**and verify that the newly connected organization is listed on the page.

To check your permissions for a GitHub organization, open your GitHub organization settings and look for your permission level next to the organization name. Organization owners can review and accept permission requests from in your organization settings. More about required permissions for GitHub for Atlassian... ## Add the app to a new GitHub organization

If no organizations are available to connect to , you’ll need to install the Jira app on a new GitHub organization.

From step five in the instructions to connect a GitHub organization above,

**Select an organization in GitHub.**

The GitHub site will open in a new tab and show a list of all the organizations available in your GitHub account. Select the organization you want to connect to .

If the organization is not shown on the list, it means you’re not a member of that organization. Contact the GitHub organization owner to invite you to the organization.

Choose the repositories you want to give access to by selecting either

**All repositories**or **Only select repositories**.

Select

**Install**and follow the steps to complete the installation. You’ll see the option to install only if you’re the owner of the GitHub organization.

If you’re not the organization owner, select

**Request**to send an email to the organization owner.

The GitHub organization owner can complete the installation of the Jira app in the new organization:

In the request email, select the

**request review page**link.

In GitHub, select

**Approve & Install**.

Now, your new organization should be available to connect to . Follow the steps in Connect a GitHub organization to complete its connection to .... ## Connect a new GitHub repository

If you selected

**All repositories** when you connected a GitHub organization, will be able to access all the repositories in that organization, including any new repositories you create.

If you selected

**Only select repositories**, any new repositories you create won’t be added automatically. Here’s how to add them:

In , select

**Apps**, then select **Manage apps**.

In the sidebar, under

**GitHub for Jira**, select **Configure.**

Find the organization that contains the repo you want to add, and select the three-dot menu (

**…**) to view available actions.

Select

**Configure**.

A new tab will open with your GitHub organization settings. Under

**Repository access**, select the dropdown **Select repositories**.

Select the repository you want to connect, then

**Save.**

If you use IP allowlists in your GitHub organization, you might have problems using GitHub for Atlassian, even if the correct IP addresses are in your IP allowlist. Here’s the workaround: How to update your GitHub IP allowlist configuration

Still need help?

__Contact our support team__

## Link your development information to work items

To link branches, commits, and pull requests to , your team must include keys in their development actions.

Find the key for the work item you want to link to, for example “JRA-123”. You can find the key in several places in :

• On the board, keys appear at the bottom of a card.

• On the work item’s details, keys appear in the navigation at the top of the page.

Check out a new branch in your repo, using the key in the branch name. For example,

`git checkout -b JRA-123-<branch-name>`.

When committing changes to your branch, use the key in your commit message to link those commits to the development panel in your work item. For example,

`git commit -m "JRA-123 <summary of commit>"`.

When you create a pull request, use the key in the pull request title.

After you push your branch, you’ll see development information in your work item.

**How to use the GitHub for Atlassian app**

Was this helpful?

## Metadata

```json
{
  "planId": "plan_48",
  "executionTime": 49124,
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

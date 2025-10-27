# Search Results

**Query:** GitLab integration Salesforce Azure Office365 O365 Microsoft API webhooks SSO authentication enterprise integrations
**Date:** 2025-10-27T14:13:31.912Z

## Answer

# GitLab Integration with Salesforce, Azure, Office 365, and Enterprise Authentication

GitLab offers comprehensive integration capabilities with enterprise platforms including Salesforce, Microsoft Azure, Office 365, and various authentication providers. These integrations enable organizations to streamline workflows, implement Single Sign-On (SSO), and automate processes across their technology stack.

## Salesforce Integration with GitLab

GitLab provides **two primary integration approaches** with Salesforce: OAuth-based authentication and CI/CD pipeline automation.

### Authentication Integration

GitLab can be configured to use Salesforce as an OAuth 2.0 authentication provider, allowing users to sign in to GitLab instances using their Salesforce credentials[2]. To enable this integration, administrators must create a Connected App in Salesforce with specific OAuth settings, including callback URLs formatted as `https://gitlab.example.com/users/auth/salesforce/callback`[2]. The configuration requires obtaining a Client ID and Client Secret from Salesforce, which are then added to GitLab's configuration file using the `omniauth_providers` settings[2]. This setup enables Just-In-Time account provisioning, automatically creating GitLab accounts for authenticated Salesforce users[2].

### CI/CD and Workflow Automation

For development operations, GitLab supports building **automated CI/CD pipelines for Salesforce deployments**[3][4]. Organizations can establish branching models that use standard Salesforce Sandboxes while implementing automatic delta deployment pipelines on GitLab[7]. Tools like Gearset enhance this integration by connecting directly to GitLab repositories and Salesforce orgs, running pipeline steps including validations, deployments, and tests without requiring manual runner configuration[4]. The integration supports triggering automated workflows when merge requests are opened in GitLab, automatically pushing changes through development, staging, and production environments[4].

## Azure Active Directory Integration

GitLab offers robust integration with **Microsoft Azure Active Directory (Azure AD)** through OAuth 2.0 and OpenID Connect protocols[1][7].

### OAuth 2.0 Configuration

To enable Azure authentication, administrators must register an application in the Azure portal and configure the redirect URI as `https://gitlab.example.com/users/auth/azure_activedirectory_v2/callback`[1][7]. The integration requires adding specific **API permissions (scopes)** under Microsoft Graph API, including `openid` and `profile` delegated permissions, or alternatively the `User.Read.All` application permission[1][7]. GitLab 17.0 and later requires migration to the Generic OpenID Connect configuration for instances using the legacy `azure_oauth2` provider[1][7].

### Configuration Implementation

The Azure integration is configured in GitLab's `gitlab.rb` file (for Linux package installations) or `config/gitlab.yml` (for self-compiled installations)[1][7]. The configuration includes the client ID, client secret, and tenant ID obtained from Azure, with support for alternative Azure clouds such as Azure Government Community Cloud by configuring the `base_azure_url` parameter[1][7]. This setup enables **Just-In-Time account provisioning**, automatically creating GitLab accounts for users authenticating through Azure AD[1][7].

## Office 365 Integration

GitLab integrates with **Microsoft Office 365** through multiple automation platforms and direct API connections[4][5][6].

### Automation Workflows

Integration platforms like Zapier and Pabbly Connect enable automated workflows between GitLab and Office 365 services[5][6]. Available triggers include events such as new GitLab issues, merge requests, or commits, which can initiate actions in Office 365 like creating calendar events, sending Outlook emails, or updating shared documents[5][6]. For example, when a merge request is created in GitLab, the system can automatically send email notifications via Outlook or schedule meetings in the Office 365 calendar[5].

### Supported Actions and Triggers

The integration supports **bidirectional automation** with specific triggers and actions for both platforms[6]. GitLab triggers include new branches, issues, and merge requests, while Office 365 actions encompass creating contacts, sending emails, managing calendar events, and updating folders[6]. Organizations can customize integrations by mapping specific GitLab events to corresponding Office 365 actions based on their workflow requirements[5][6].

## Enterprise SSO and Authentication

GitLab supports multiple enterprise authentication methods including **SAML, LDAP, OAuth 2.0, and OmniAuth providers**[3].

### SAML Configuration

For enterprise deployments, GitLab can be configured with SAML-based SSO to integrate with identity providers like Azure AD. This implementation involves creating a SAML application in Azure AD, configuring the necessary assertions and endpoints, and updating GitLab's configuration with SAML details including the identity provider's SSO URL, certificate, and entity ID. The setup enables centralized authentication management and enhances security by eliminating multiple username-password combinations.

### LDAP Integration

GitLab supports integration with **any LDAP-compliant directory service** including Microsoft Active Directory, Apple Open Directory, and 389 Directory Server[3]. The LDAP configuration allows users to authenticate using their GitLab username or email with their directory password[3]. Synchronization between LDAP and GitLab occurs daily at 1:30 AM by default, during which user accounts are updated or blocked based on their LDAP status[3]. Administrators can disable LDAP UI login while maintaining synchronization, which is particularly useful when external authentication methods like SAML are enabled[3].

## API Integration and Webhooks

GitLab provides **comprehensive API support** for custom integrations with enterprise systems[1]. Organizations can leverage webhooks to trigger automated workflows based on GitLab events, enabling real-time synchronization with external applications. The platform supports custom API calls to specific endpoints, allowing developers to build tailored integrations that meet specific business requirements[1]. This flexibility enables organizations to create sophisticated automation workflows that connect GitLab with their entire technology ecosystem, including CRM systems, project management tools, and communication platforms.

## Citations

### 1. Use Salesforce as an OAuth 2.0 authentication provider

**URL:** https://docs.gitlab.com/integration/salesforce/

# Use Salesforce as an OAuth 2.0 authentication provider

- Tier: Free, Premium, Ultimate

- Offering: GitLab Self-Managed

You can integrate your GitLab instance with Salesforce to enable users to sign in to your GitLab instance with their Salesforce account.... ## Create a Salesforce Connected App

To enable Salesforce OmniAuth provider, you must use the Salesforce credentials for your GitLab instance. To get the credentials (a pair of Client ID and Client Secret), you must create a Connected App on Salesforce.

Sign in to Salesforce.

In Setup, enter

`App Manager`in the Quick Find box, select

**App Manager**, then select **New Connected App**.

Fill in the application details into the following fields:

**Connected App Name**and **API Name**: Set to any value but consider something like

`<Organization>'s GitLab`,

`<Your Name>'s GitLab`, or something else that is descriptive.

**Contact Email**: Enter the contact email for Salesforce to use when contacting you or your support team. **Description**: Description for the application.

Select

**API (Enable OAuth Settings)**and select **Enable OAuth Settings**.

Fill in the application details into the following fields:

**Callback URL**: The callback URL of your GitLab installation. For example,

`https://gitlab.example.com/users/auth/salesforce/callback`.

**Selected OAuth Scopes**: Move

`Access your basic information (id, profile, email, address, phone)`and

`Allow access to your unique identifier (openid)`to the right column.... Select

**Save**.

On your GitLab server, open the configuration file.

For Linux package installations:

`sudo editor /etc/gitlab/gitlab.rb`

For self-compiled installations:

`cd /home/git/gitlab sudo -u git -H editor config/gitlab.yml`

Configure the common settings to add

`salesforce`as a single sign-on provider. This enables Just-In-Time account provisioning for users who do not have an existing GitLab account.

Add the provider configuration.

For Linux package installations:

`gitlab_rails['omniauth_providers'] = [ { name: "salesforce", # label: "Provider name", # optional label for login button, defaults to "Salesforce" app_id: "SALESFORCE_CLIENT_ID", app_secret: "SALESFORCE_CLIENT_SECRET" } ]`

For self-compiled installations:

`- { name: 'salesforce', # label: 'Provider name', # optional label for login button, defaults to "Salesforce" app_id: 'SALESFORCE_CLIENT_ID', app_secret: 'SALESFORCE_CLIENT_SECRET' }`

Change

`SALESFORCE_CLIENT_ID`to the Consumer Key from the Salesforce connected application page.

Change

`SALESFORCE_CLIENT_SECRET`to the Consumer Secret from the Salesforce connected application page.... Save the configuration file.

For the changes to take effect:

- If you installed using the Linux package, reconfigure GitLab.

- If you self-compiled your installation, restart GitLab.

On the sign in page, there should now be a Salesforce icon below the regular sign in form. Select the icon to begin the authentication process. Salesforce asks the user to sign in and authorize the GitLab application. If everything goes well, the user is returned to GitLab and is signed in.

GitLab requires the email address of each new user. After the user is signed in using Salesforce, GitLab redirects the user to the profile page where they must provide the email and verify the email.

### 2. Use Salesforce as an OAuth 2.0 authentication provider

**URL:** https://docs.gitlab.com/integration/salesforce/

# Use Salesforce as an OAuth 2.0 authentication provider

- Tier: Free, Premium, Ultimate

- Offering: GitLab Self-Managed

You can integrate your GitLab instance with Salesforce to enable users to sign in to your GitLab instance with their Salesforce account.... ## Create a Salesforce Connected App

To enable Salesforce OmniAuth provider, you must use the Salesforce credentials for your GitLab instance. To get the credentials (a pair of Client ID and Client Secret), you must create a Connected App on Salesforce.

Sign in to Salesforce.

In Setup, enter

`App Manager`in the Quick Find box, select

**App Manager**, then select **New Connected App**.

Fill in the application details into the following fields:

**Connected App Name**and **API Name**: Set to any value but consider something like

`<Organization>'s GitLab`,

`<Your Name>'s GitLab`, or something else that is descriptive.

**Contact Email**: Enter the contact email for Salesforce to use when contacting you or your support team. **Description**: Description for the application.

Select

**API (Enable OAuth Settings)**and select **Enable OAuth Settings**.

Fill in the application details into the following fields:

**Callback URL**: The callback URL of your GitLab installation. For example,

`https://gitlab.example.com/users/auth/salesforce/callback`.

**Selected OAuth Scopes**: Move

`Access your basic information (id, profile, email, address, phone)`and

`Allow access to your unique identifier (openid)`to the right column.... Select

**Save**.

On your GitLab server, open the configuration file.

For Linux package installations:

`sudo editor /etc/gitlab/gitlab.rb`

For self-compiled installations:

`cd /home/git/gitlab sudo -u git -H editor config/gitlab.yml`

Configure the common settings to add

`salesforce`as a single sign-on provider. This enables Just-In-Time account provisioning for users who do not have an existing GitLab account.

Add the provider configuration.

For Linux package installations:

`gitlab_rails['omniauth_providers'] = [ { name: "salesforce", # label: "Provider name", # optional label for login button, defaults to "Salesforce" app_id: "SALESFORCE_CLIENT_ID", app_secret: "SALESFORCE_CLIENT_SECRET" } ]`

For self-compiled installations:

`- { name: 'salesforce', # label: 'Provider name', # optional label for login button, defaults to "Salesforce" app_id: 'SALESFORCE_CLIENT_ID', app_secret: 'SALESFORCE_CLIENT_SECRET' }`

Change

`SALESFORCE_CLIENT_ID`to the Consumer Key from the Salesforce connected application page.

Change

`SALESFORCE_CLIENT_SECRET`to the Consumer Secret from the Salesforce connected application page.... Save the configuration file.

For the changes to take effect:

- If you installed using the Linux package, reconfigure GitLab.

- If you self-compiled your installation, restart GitLab.

On the sign in page, there should now be a Salesforce icon below the regular sign in form. Select the icon to begin the authentication process. Salesforce asks the user to sign in and authorize the GitLab application. If everything goes well, the user is returned to GitLab and is signed in.

GitLab requires the email address of each new user. After the user is signed in using Salesforce, GitLab redirects the user to the profile page where they must provide the email and verify the email.

### 3. Use Salesforce as an OAuth 2.0 authentication provider

**URL:** https://docs.gitlab.com/integration/salesforce/

# Use Salesforce as an OAuth 2.0 authentication provider

- Tier: Free, Premium, Ultimate

- Offering: GitLab Self-Managed

You can integrate your GitLab instance with Salesforce to enable users to sign in to your GitLab instance with their Salesforce account.... ## Create a Salesforce Connected App

To enable Salesforce OmniAuth provider, you must use the Salesforce credentials for your GitLab instance. To get the credentials (a pair of Client ID and Client Secret), you must create a Connected App on Salesforce.

Sign in to Salesforce.

In Setup, enter

`App Manager`in the Quick Find box, select

**App Manager**, then select **New Connected App**.

Fill in the application details into the following fields:

**Connected App Name**and **API Name**: Set to any value but consider something like

`<Organization>'s GitLab`,

`<Your Name>'s GitLab`, or something else that is descriptive.

**Contact Email**: Enter the contact email for Salesforce to use when contacting you or your support team. **Description**: Description for the application.

Select

**API (Enable OAuth Settings)**and select **Enable OAuth Settings**.

Fill in the application details into the following fields:

**Callback URL**: The callback URL of your GitLab installation. For example,

`https://gitlab.example.com/users/auth/salesforce/callback`.

**Selected OAuth Scopes**: Move

`Access your basic information (id, profile, email, address, phone)`and

`Allow access to your unique identifier (openid)`to the right column.... Select

**Save**.

On your GitLab server, open the configuration file.

For Linux package installations:

`sudo editor /etc/gitlab/gitlab.rb`

For self-compiled installations:

`cd /home/git/gitlab sudo -u git -H editor config/gitlab.yml`

Configure the common settings to add

`salesforce`as a single sign-on provider. This enables Just-In-Time account provisioning for users who do not have an existing GitLab account.

Add the provider configuration.

For Linux package installations:

`gitlab_rails['omniauth_providers'] = [ { name: "salesforce", # label: "Provider name", # optional label for login button, defaults to "Salesforce" app_id: "SALESFORCE_CLIENT_ID", app_secret: "SALESFORCE_CLIENT_SECRET" } ]`

For self-compiled installations:

`- { name: 'salesforce', # label: 'Provider name', # optional label for login button, defaults to "Salesforce" app_id: 'SALESFORCE_CLIENT_ID', app_secret: 'SALESFORCE_CLIENT_SECRET' }`

Change

`SALESFORCE_CLIENT_ID`to the Consumer Key from the Salesforce connected application page.

Change

`SALESFORCE_CLIENT_SECRET`to the Consumer Secret from the Salesforce connected application page.... Save the configuration file.

For the changes to take effect:

- If you installed using the Linux package, reconfigure GitLab.

- If you self-compiled your installation, restart GitLab.

On the sign in page, there should now be a Salesforce icon below the regular sign in form. Select the icon to begin the authentication process. Salesforce asks the user to sign in and authorize the GitLab application. If everything goes well, the user is returned to GitLab and is signed in.

GitLab requires the email address of each new user. After the user is signed in using Salesforce, GitLab redirects the user to the profile page where they must provide the email and verify the email.

### 4. Use Salesforce as an OAuth 2.0 authentication provider

**URL:** https://docs.gitlab.com/integration/salesforce/

# Use Salesforce as an OAuth 2.0 authentication provider

- Tier: Free, Premium, Ultimate

- Offering: GitLab Self-Managed

You can integrate your GitLab instance with Salesforce to enable users to sign in to your GitLab instance with their Salesforce account.... ## Create a Salesforce Connected App

To enable Salesforce OmniAuth provider, you must use the Salesforce credentials for your GitLab instance. To get the credentials (a pair of Client ID and Client Secret), you must create a Connected App on Salesforce.

Sign in to Salesforce.

In Setup, enter

`App Manager`in the Quick Find box, select

**App Manager**, then select **New Connected App**.

Fill in the application details into the following fields:

**Connected App Name**and **API Name**: Set to any value but consider something like

`<Organization>'s GitLab`,

`<Your Name>'s GitLab`, or something else that is descriptive.

**Contact Email**: Enter the contact email for Salesforce to use when contacting you or your support team. **Description**: Description for the application.

Select

**API (Enable OAuth Settings)**and select **Enable OAuth Settings**.

Fill in the application details into the following fields:

**Callback URL**: The callback URL of your GitLab installation. For example,

`https://gitlab.example.com/users/auth/salesforce/callback`.

**Selected OAuth Scopes**: Move

`Access your basic information (id, profile, email, address, phone)`and

`Allow access to your unique identifier (openid)`to the right column.... Select

**Save**.

On your GitLab server, open the configuration file.

For Linux package installations:

`sudo editor /etc/gitlab/gitlab.rb`

For self-compiled installations:

`cd /home/git/gitlab sudo -u git -H editor config/gitlab.yml`

Configure the common settings to add

`salesforce`as a single sign-on provider. This enables Just-In-Time account provisioning for users who do not have an existing GitLab account.

Add the provider configuration.

For Linux package installations:

`gitlab_rails['omniauth_providers'] = [ { name: "salesforce", # label: "Provider name", # optional label for login button, defaults to "Salesforce" app_id: "SALESFORCE_CLIENT_ID", app_secret: "SALESFORCE_CLIENT_SECRET" } ]`

For self-compiled installations:

`- { name: 'salesforce', # label: 'Provider name', # optional label for login button, defaults to "Salesforce" app_id: 'SALESFORCE_CLIENT_ID', app_secret: 'SALESFORCE_CLIENT_SECRET' }`

Change

`SALESFORCE_CLIENT_ID`to the Consumer Key from the Salesforce connected application page.

Change

`SALESFORCE_CLIENT_SECRET`to the Consumer Secret from the Salesforce connected application page.... Save the configuration file.

For the changes to take effect:

- If you installed using the Linux package, reconfigure GitLab.

- If you self-compiled your installation, restart GitLab.

On the sign in page, there should now be a Salesforce icon below the regular sign in form. Select the icon to begin the authentication process. Salesforce asks the user to sign in and authorize the GitLab application. If everything goes well, the user is returned to GitLab and is signed in.

GitLab requires the email address of each new user. After the user is signed in using Salesforce, GitLab redirects the user to the profile page where they must provide the email and verify the email.

### 5. GitLab SSO with SAML and LDAP

**URL:** https://www.youtube.com/watch?v=VP8Rwvtzmjg

## GitLab Unfiltered
##### Sep 28, 2023 (0:34:21)
GitLab's Samer Akkoub explains how to implement SSO into your GitLab instance with SAML and LDAP... {ts:2} hello everyone and thank you for joining me on this session today my name is samarku I'm a senior alliances and channel Solutions architecture in this recording I'll try to explain and simplify gitlabsing aside on ldap
{ts:17} and Omni of integration but before I do that let's review together the GitHub authentication and authorization documentation as you can see gitlab integrates with a number of omni auth providers and some external authentication and authorization providers such as build up
{ts:37} Google secure Elder Samuel 4dclub.com and smart card but the thing I want to focus on this page is this table actually which explains the difference between SAS and self-managed gitlab when it comes to a user's provisioning users
{ts:57} profile update users authentication and of course the behavior upon user removal for example user provisioning in the SAS is available only through the scim and 7. meanwhile in the gitlabegi club self-managed it's available on the Elder
{ts:79} Samuel omniotic providers and Sim and the SAS user provisioning means the user is added to the group but not a new user added to the actual github.com instance in the self-managed user provisioning means the a new user will
{ts:96} be added into the giggler instance updating user detail it... 's not available in the hitlab.com while I can do that through ldap synchronization in the self-managed git lab and I will show you that in a second
{ts:113} for the authentication and the github.com Samuel can be configured on the top level group so if I have a group hierarchy with multiple groups and direct only at the very top level group I can configure saml integration for Authentication so that a user will look into the
{ts:132} gitlab.com normally but once he clicks on that group you will be redirected to the saml identity provider to be authenticated on the other side when the gitlab self-managed authentication can be provided through ldap generic auth 2.0 Samuel kerbros JWT smart card and
{ts:153} omnios providers and I will show you the ldap and saml integration and in decision later on also for the provider to gitlab role synchronization or roles in synchronization for the sense on the group level family group synchronization can be enabled so that an a group from
{ts:175} the saml assertion can be mapped to a group in gitlab while in the gitlab self-managed both ldap and semicroxynchronization and linking actually is supported and the last but definitely and at least user
{ts:193} removal in the gitlab.com user removal again similar to the user addition means the user will be removed from the group not actually blocked as a user from the gitlab.com instance on the other side for the self-managed user removal means a user... {ts:212} will be removed from the group and will be flagged as a block user from the instance and also that's available through Sim so it is very important to review this table when it comes to designing the CSO and users provisioning and authentication for your instance
{ts:232} depending on which consumption model you have for gitlab the SAS or the self-managed and what features you want to apply it really directs you to to the documentation and where to configure these functions because it really differs excellent this is good for here as I said before this session is for the
{ts:251} ldab and server authentication so let's dive into some of the key points when it comes to the ldap integration again what I'm trying to do here is to summarize the key or let's say the most frequently asked questions or points or things that usually we think about when
{ts:271} it comes to ldav integration first integration supports any ldap compliant directory basically almost any Elder service available today would be able to integrate with gitlab any LDA compliant interactive of course Microsoft active
{ts:288} directory Apple open open ldap and 389 cool can I configure multiple entire directors for the gitlab instance absolutely all what I'm describing here is for gitlab self-match just make it very clear users can authenticate with Git using their gitler username or their email and... {ts:311} in the password this is extremely important does it mean that I have in-depth integration in the background between gitlab and ldap server actually I think it is hybrid here doesn't mean that I have this integration that the user will not be able if he already has a username and password already registered in the
{ts:331} gitlab server that they will not be able to log in they would still be able to login that's one of the reasons you may consider disabling users registration on the gitlab portal if you have ldap integration in the background because maybe you want to have all the users
{ts:351} coming from your Elder directory and not to enable them to register directly to the instance support the synchronization between the ldap server and the gitlab server will happen once a day that's the default
{ts:368} behavior and I like to be precise it will happen at 1 30 a.m based on the server timing of course to do this synchronization and in this synchronization if the user is like based on the email address matching the user is doesn't exist has been removed from the ldap has been placed under the
{ts:386} blocked or moved out of the base domain in the ldap he will be flagged as a block user and in gitlab now can we change this schedule can we make it based on a different or multiple times a day absolutely yes you can change but so... {ts:599} group or synchronous to that the group will have access projects under that group based on the assigned role of course okay lwi can be disabled especially when sample authentication is enabled I'll cover that more later but quickly here basically if I have a different
{ts:618} authentication process for my users uh simply I'm using an external authentication with multi-factor authentication maybe enabled I don't want my users to still be able to locate through my Elder because basically they are bypassing that external
{ts:634} authentication so what I can do is enable the ldap of synchronization in the background but also uh disable the UI login for users to looking through that that in the server okay the last Point here is very
{ts:653} important the last point on the right ldap synchronization update users and group information for existing gitlab users that have ldap identity as a it does not create a new gitlab users through ldap so when we have in-depth synchronization
{ts:671} between gitlab and ldap similar to this here this in-depth synchronization will not create a new user by default into a gitlab now when that user will be created the user will be created only if this user logs into gitlab through the
{ts:689} that in the authentication and then he will be redirected to the authentication through the ldap and the account will be equating actually let me show you as we already covered most of the LW integration let me show you how do I do the ldap configuration so if I open my... {ts:707} gitlab.rb file this is a section where you do Elder configuration basically what we say is GitHub and true and then I'... m providing the gitlab server details actually I am using this sample online gitlab ldap server which is this one
{ts:723} here basically this is a sample in the This Server these are the connection details this is the port the C and everything so all what I had to do is copy that and put it into my ldap configuration in the gitlab.rb of course that in-depth Server
{ts:742} doesn't support TLS so I had to use plane and basically that's it once you have that you just reconfigure the instance and that's it you have an instance configure so because I have the ldap integration I have two tabs now the standard one as you would expect this is
{ts:760} where normal users registered in registered in gitlab will login and then you have the Elder tab one where users coming from the ldap well login now despite I have this synchronization still users are not created inside my
{ts:778} gitlab server and to prove that if I look in through as a root as an admin if I go under my ad main area so I go under users and then these are all the users here we have our friend Albert Einstein so from all of these users only this one
{ts:796} which I used before for this thing is looked in so let... {ts:1181} which as I said before is very useful when it comes to external contractors basically or maybe other use cases okay excellent so now let's move into the salmon actually Samuel and Omni author integration are almost the same exact steps and for my use case here just as
{ts:1202} an example I am using the out of all the whole list here I'm using the off integration but again each of these Omni of providers we have fully documented steps on how to do that configuration but for my odd zero I'm
{ts:1219} using it for both Samuel and Omni authindication and I will switch between the two to show you the difference Excel start with this is my account or what I had to do is look at them going through applications and then applications here and I've created an
{ts:1240} application for my gitlab you just create an application and here we go this is all the information you will need to do the configuration the only thing you will need to fill is this callback URL basically once the authentication is done where the user should be redirected because I'm using
{ts:1258} 2.0 for both ML and only of integration I have to call back URLs because I'm using the same all zero provider uh as omnios and saml provide excellent in my case here I have I believe in this example let

## Metadata

```json
{
  "planId": "plan_26",
  "executionTime": 66443,
  "replanned": false
}
```

## Reasoning Insights

- Query complexity: medium (1.30)
- Using advanced heuristic analysis

**Confidence:** 85.0%

## Planning Log

```
🎯 GOAP Planning & Execution Log
================================
🧠 Strange Loop Reasoning:
  • Query complexity: medium (1.30)
  • Using advanced heuristic analysis
  • Confidence: 85.0%

📋 Plan Execution Summary:
  • Steps executed: 4
  • Success: Yes
  • Replanned: No
```

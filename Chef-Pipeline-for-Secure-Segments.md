The '''Chef Pipeline for Secure Segments''' is used for enabling CI/CD for infrastructure as code in the secure network subnets. Due to security requirements, bootstrapping nodes located within Target's secure network subnets to Target's Core network Chef server (https://chef001.target.com) is NOT allowed. Any servers/nodes that reside within Target's secure network subnets network must leverage a dedicated Chef instance (https://chef-ss.target.com). 

[[File:chef-dmz.png|250px]] [[File:chef-core.png|260px]] [[File:chef-ss.png|250px]]

== Chef-SS Pipeline Onboarding ==

=== Step 1: Create a new Chef-SS organization ===
{| class="mw-collapsible mw-collapsed wikitable"
!
|-
|

Creating an organization on Chef-SS is now fully self service. If you need help follow the steps below.
# Ensure you are a member of the APP-Chef-SECURE-User-Prod entitlement from MyAccess (requires mgr approval). [http://wiki.target.com/tgtwiki/index.php/Chef#Create_an_Organization Getting Access]
# Log into https://chef-ss.target.com
#* If this is your first time logging into, click '''Link Account''' on the left side of the page
# Create org
#* If you are not a member of an organization already, click the '''Create Organization''' button in the lower left corner.
#* If you are a member of an organization already, navigate to the '''Administration''' tab, then '''Organizations''', then click '''Create'''
|}

=== Step 2: Create the chef-repo-ss-chefOrgName GitHub repository for managing your Chef organization ===
{| class="mw-collapsible mw-collapsed wikitable"
!
|-
|

For an example and templates of the steps below, see https://git.target.com/bullseye/chef-repo-ss-bullseye
* If you don't already have a GitHub Organization, create one called ''team_name'' ''(ex. Bullseye)''
* Within your GitHub Organization, create a new repository called ''chef-repo-ss-chefOrgName'' and add a Jenkinsfile, Berksfile, and .chef/knife.rb file (you can copy the files from the chef-repo-ss-bullseye example with minor tweaks). These are the files necessary to add your chef-repo-ss-chefOrgName repository to the pipeline and upload cookbooks to your Chef organization - more details on uploading cookbook to your Chef organization are available in the ''Uploading Cookbooks to your Chef Org''. 
** The additional folders and files listed in the chef-repo-ss-bullseye example are for managing roles, data bags, and environments through code and additional details on those are below in the ''Uploading Chef Environments, Roles, and Data Bags''' section.
|}

=== Step 3: Add the chef-repo-ss-chefOrgName to the pipeline ===
{| class="mw-collapsible mw-collapsed wikitable"
!
|-
|

With the files described in step 2 added to your chef-repo, you need to decide whether you want to manage the pipeline job or the RapiD team should.  Below are the steps and links to accomplish either.

'''For the RapiD team to manage the pipeline'''

By having the RapiD team manage the pipeline job, they will take care of the credentials needed to upload roles, data bags, environments and cookbooks to your org and the JAYS instance (Jenkins at Your Service) it runs on. Functionally, the pipeline job watches the chef-repo-ss-chefOrgName for changes and builds whenever there is a push to the master branch. When it receives that trigger, it will clone the repository and run the commands defined in the Jenkinsfile. Follow the below steps if you would like the the RapiD team to manage the pipeline job.
* In your chef-repo-ss-chefOrgName repository, create a webhook (Settings -> Hooks & Services -> Add webhook) pointing to the RapiD team's JAYS instance with the following details:
** Payload URL: https://rapid.e.jenkins.target.com/github-webhook/
** Content type: application/json
** Secret: leave this blank
** Which events would you like to trigger this webhook?: Just the push event
** Active: this should be checked
* Add your chef-repo-ss-chefOrgName to the pipeline jobs by submitting a pull request against the ''chef-securesegment/job-manager'' GitHub repo adding your repository to the ''/jobs/chef_repos.groovy'' file (Example below)
** Link: https://git.target.com/chef-securesegment/job-manager
** ''chef_repos.groovy example''
<pre>
bullseye = [
  chefOrg: 'bullseye',
  gitOrg: "bullseye",
  chefRepo: "chef-repo-ss-bullseye",
  emails: "your.email@target.com" 
]

all_orgs = [ bullseye, rapid, tgt_ss ]
</pre>

Once this pull request is merged, you are successfully onboarded to the Chef Pipeline for SS!

'''For your team to manage the pipeline'''

By having your team manage the pipeline, you'll need to either onboard your chef-repo-ss-chefOrgName to JAYS or Drone. 
* For information on using Drone: https://drone-docs.us-central-1.core.k8s.tgt/a-plugins/chef/
* For information on using JAYS: https://jenkins-docs.us-central-1.core.k8s.tgt/04-pipeline/chef/
|}

== Post Chef Onboarding Tasks ==

=== Publishing cookbooks you wrote to Target's Supermarket ===
{| class="mw-collapsible mw-collapsed wikitable"
!
|-
|

Supermarket is a searchable repository of cookbooks that are ready to be uploaded to a Chef org and applied to a node. In this pipeline there are two Supermarkets used - public and internal. Public Supermarket contains all community/externally written cookbooks. Target's internal Supermarket is the primary source of truth for Target developed cookbooks.  It is important cookbooks shared to the internal Supermarket follow Test Driven Development guidelines and that you are not introducing anything that may violate Target's security guidelines (SCML).  It is highly recommended each cookbook runs style, unit, and integration testing. There are links below for more details on each.

* Supermarkets
** Public Supermarket: https://supermarket.chef.io
** Internal Supermarket: https://supermarket.target.com

* Testing links
** Style testing: https://docs.chef.io/ruby.html
** Unit testing: https://docs.chef.io/chefspec.html 
** Integration testing: https://docs.chef.io/kitchen.html

There are several ways to share Target written cookbooks to Supermarket once it is ready. Below are a few options. 
* Using RapiD team's managed service: https://git.target.com/rapid/supermarket_job-manager
* Using Drone: https://drone-docs.us-central-1.core.k8s.tgt/a-plugins/supermarket/
* Manually: https://docs.chef.io/plugin_knife_supermarket.html
|}

=== Uploading Cookbooks to your Chef Org ===
{| class="mw-collapsible mw-collapsed wikitable"
!
|-
|

Each Chef organization will have a chef-repo-ss-chefOrgName GitHub repository containing a '''Berksfile'''. This Berksfile will be used to manage/control which cookbooks (and dependencies) get uploaded to your Chef Organization. It is recommended to only add the cookbooks that are explicitly called in your nodes run list as Berkshelf is able to do the dependency management for you and upload those cookbooks as well.  Once onboarded to the pipeline, JAYS or Drone will trigger on a push to the master branch, essentially running the commands '''berks install, berks update, berks upload'''. 

Using a Berksfile allows your team to be the gatekeeper for what gets uploaded to your Org and propagated to the nodes bootstrapped.  As a reminder, the users maintaining the chef-repo-ss-chefOrgName GitHub repository are  responsible/accountable for any changes to the Chef Org.
|}

=== Uploading Chef Environments, Roles, and Data Bags ===
{| class="mw-collapsible mw-collapsed wikitable"
!
|-
|

Each Chef organization will have a chef-repo-ss-chefOrgName GitHub repository and within it, following Chef's recommendation for managing '''environments''', '''roles''', and '''data bags''', will be folders name roles, environments, and data_bags. Within those folder will be JSON files describing/configuring each item. The main benefit to this over using the web UI is all changes now have a much more accessible audit trail and are more easily tracked through code. Once onboarded to the pipeline, JAYS or Drone will trigger on a push to the master branch , essentially running the commands ''knife upload /environments, knife upload /data_bags, knife upload roles''. 

* For more information:
** chef-repo Docs - https://docs.chef.io/chef_repo.html
** Data Bags: https://docs.chef.io/data_bags.html
** Environments: https://docs.chef.io/environments.html#json
** Roles: https://docs.chef.io/roles.html#json

Using a Berksfile allows your team to be the gatekeeper for what gets uploaded to your Org and propagated to the nodes bootstrapped.  As a reminder, the users maintaining the chef-repo-ss-chefOrgName GitHub repository are  responsible/accountable for any changes to the Chef Org.
|}

=== Making an Artifact Available in the SS ===
{| class="mw-collapsible mw-collapsed wikitable"
!
|-
|

'''Artifacts''' (packages, binaries, gems, etc.) are made available to the secure network via a separate Artifactory instance (https://binrepo-ss.target.com/artifactory).  This instances contains only remote repositories that point to a local, remote, or virtual repository on the Artifactory instance in the Core network (https://binrepo.target.com/artifactory).  Deployments directly to the secure network Artifactory instance are not allowed from both a simplicity and security standpoint.  It is important any repo you would like available in the secure network is well controlled and the proper ACLs are in place to control Deploy and Manage access.  Repos with improper controls in place will not be approved.

* To add a repository to Artifactory SS, open a pull request against chef-securesegment/artifactory_repositories adding a JSON file that will be used to configure the repo.  In the repos folder, there is an example template to use called example.json 
** https://git.target.com/chef-securesegment/artifactory-ss-repositories

As a reminder, the users with manage or deploy access are responsible for the contents in their repository. 
|}

=== Bootstrapping Nodes to your Chef-SS Org ===
{| class="mw-collapsible mw-collapsed wikitable"
!
|-
|
''Note:  If using VMaaS, your node will by default be boostrapped into the build Chef Org.''

Note: sudo/administrative access to the node you are bootstrapping is required

# Log into https://chef-ss.target.com and navigate to the Administration page.
# Select your organization name and from the left panel select 'Reset validation key'  (this is only needed if you don't already have the validation key)
# On the node, place the validator in /etc/chef/validation.pem
# On the node, delete the current client.pem file in /etc/chef/
# Create or edit the client.rb to: 
## Change URL to reference your org_name (if not already moved there via VMaaS)
## Update value of validation_client_name to  "<your chef org name>-validator"
# If specifying an initial run_list, create a json file with the run_list
# run chef-client -j json_file_with_run_list -E ENVIRONMENT_NAME (remove the -j option if not specifying a run_list)

See https://docs.chef.io/ctl_chef_client.html for more information
|}

== Recent Changes ==

=== May 31, 2017 ===
The recent security approved changes have put control back in the consumers hand. Below are a list of changes.
* The Chef Server has been moved to the core
* The Chef UI is turned on
* Users can be granted admin access to their org. Open a ServiceNow request (Automation->Infrastructure as Code) or ask in the Chef HipChat room for access to your org
* The pipeline job that manages roles, environments, data bags, cookbooks can now be managed by the RapiD team or the Chef org owners
* For Chef org owners choosing to have the RapiD team manage the pipeline job, it has been...
** consolidated and simplified into one job
** migrated to https://rapid.e.jenkins.target.com/job/infra-code_pipeline/job/secure/
** migrated to a Pipeline job in JAYS rather than freestyle job
* The Jenkins-SS server has been decommissioned as it is no longer needed
* MiniMart has been decommissioned as it is no longer needed (sources in the Berksfile can point to supermarket.target.com and supermarket.chef.io)
* The Artifactory server has been moved to the core
* The Git Restricted server has been decommissioned as it is no longer needed

== Architecture of Chef-SS pipeline ==

=== Iteration 1 - Oct. 2015 ===
The goal here was MVP - get an infrastructure as code pipeline that is security approved out the door and into the hands of the customers. There were a lot of unknowns which led it to not be prettiest or easiest pipeline to use, but it worked.

[[File:infra-code-ss-pipeline-v1.png|1000px]]

=== Iteration 2 - May 2017 === 
After working out the pain points, understanding security and compliance regulations better, and increased growth, the goal was to make it user friendly and put the power back in the consumers hand.

[[File:infra-code-ss-pipeline-v2.png|1000px]]

== Additional Chef Pipelines ==
* http://wiki.target.com/tgtwiki/index.php/Chef_Pipeline_for_Core
* http://wiki.target.com/tgtwiki/index.php/Chef_Pipeline_for_DMZ


[[Category:Chef]]

Any servers/nodes that reside within Target's core networks in the datacenter should leverage the core Chef instance (chef001.target.com).  The '''Chef Pipeline for Core''' is a pattern used for enabling CI/CD for infrastructure as code in the core networks in the Datacenters.  The pipeline consists of GitHub Enterprise, Chef, Chef Supermarket, and Jenkins.  For Pipeline patterns for Secure Segments or DMZ, please see Links section at the bottom of this page.

[[File:Chef-CICD-Pipeline.png|500px]]

== Quick Links (For those already onboarded) ==
For more details, see Post Chef Onboarding Tasks section.

'''To publish a Target cookbook to Supermarket:'''
        https://git.target.com/rapid/supermarket_job-manager

'''To update the environments, roles, data bags, and/or cookbooks available in your Chef organization:'''
        https://git.target.com/<team_github_org>/chef-repo-<org_name>

== Core Chef Pipeline Onboarding ==
{| class="mw-collapsible mw-collapsed wikitable"
!PRE-REQ: Request NUIDs for the pipeline
|-
|
* If you don't already have NUIDs, you will need one for Jenkins to integrate with Chef as well as Github
* To get them requested, follow the guidelines here http://wiki.target.com/tgtwiki/index.php/Automation_Pipeline_NUIDs
|}

{| class="mw-collapsible mw-collapsed wikitable"
!STEP 1: Get your Chef Org ready on chef001.target.com
|-
|
* Create a new Chef Organization on https://chef001.target.com (if you don't already have one).  
**An org can be created through the Chef Manage UI under Administration->Organizations->Create.
* Add your Chef NUID to your Org.  
**Follow the instructions at: http://wiki.target.com/tgtwiki/index.php/Chef#Request_and_Add_a_NUID_to_a_Chef_Organization
* If this is a new NUID in your Org, generate a new private key.  
**IMPORTANT: Be careful if this ID is already in use in Chef.  Resetting the key will affect anything using the existing key.  
**To create new key, select Administration->Users->Username->Actions->Reset Key.  
* Save/download the private key to a .pem file, you will need this later in STEP 4
|}

{| class="mw-collapsible mw-collapsed wikitable"
! STEP 2: Publish your Target Developed Cookbook(s) to Target's Supermarket (if necessary)
|-
|

''This step is not required to complete the pipeline set up but will be necessary if you need to publish new cookbooks if they are not already in Target's Chef Supermarket.''

Target's internal '''Chef Supermarket''' https://supermarket.target.com is the primary source of truth for Target developed cookbooks. Cookbooks available here can be used within the core network and must also be published here as a first step before they can be made available in Secure Segments or DMZ.  It is important to make sure your cookbook follows [http://wiki.target.com/tgtwiki/index.php/Test-Driven_Development Test Driven Development] guidelines and that you are not introducing anything that may violate Target's security guidelines (SCML).  Following the process below, Jenkins will run a series of tests based on the Rakefile in your cookbooks to verify that minimum standards are met before uploading to SuperMarket.

To publish a cookbook to Target's Supermarket:
<ol>
<li>Add the SVGHE01 user to your github repo with write access</li>
<li>For this process to work you need a base set of properties set in your kitchen.yml (some of these are set by downloading the openrc.sh file from your openstack project, the others you will have to set yourself for local development)</li>
<pre>
driver:
  openstack_username: <%= ENV['OS_USERNAME'] %>
  openstack_api_key: <%= ENV['OS_PASSWORD'] %>
  openstack_auth_url: <%= ENV['OS_AUTH_URL'] %>/tokens
  openstack_tenant: <%= ENV['OS_TENANT_NAME'] %>
  floating_ip_pool: <%= ENV['FLOATING_IP_POOL'] || 'your floating ip pool attached to your network' %> 
  network_ref: <%= ENV['NETWORK_REF'] || '/your network name/' %>
  key_name: <%= ENV['KEY_NAME'] || 'the name of your key in openstack' %>
  private_key_path: <%= ENV['OS_PRIVATE_KEY'] || '$HOME/.ssh/id_rsa' %> # or the path to another key if you are using a different one
  public_key_path: <%= ENV['OS_PUBLIC_KEY'] || '$HOME/.ssh/id_rsa.pub' %> # or the path to another key if you are using a different one
  platforms:
- name: RHEL7_openstack
  transport:
    username: cloud-user
    ssh_key: <%= ENV['SSH_KEY_FILE'] %>
    # private_key_path: <%= ENV['OS_KEY_NAME'] %>
</pre>
<li>Fork this repo https://git.target.com/rapid/supermarket_job-manager and follow the instructions in the README.md</li>
<li>Create a branch and add/update the jobs/supermarket.groovy file to include the cookbooks your team maintains (please keep list in alphabetical order based on GitHub org then cookbook name) '''Ensure your GitHub org and cookbook name have the same letter casing that appears in GitHub.'''</li>
<li>Submit a pull request, ensure the uppercase/lowercase letters in this pull request match '''exactly''' what is in GitHub (rAPId team will review the PR and merge)</li>
<li>In order for the pipeline to watch this repository, you need to enable 2 web hooks. To create/enable the web hooks navigate to your <chef_cookbook_repo_name>, click Settings, go to Webhooks & services, and click Add Webhook. After populating the web hook fields, click the Add Webhook button to enable it. </li>

Here is what the web hooks should look like. 

*https://supermarket.e.jenkins.target.com/github-webhook/
*https://supermarket.e.jenkins.target.com/ghprbhook/

[[File:Git managePR webhooks.png|200px]] [[File:Git push webhook_configured.png|600px]]

|}
</ol>
{| class="mw-collapsible mw-collapsed wikitable"
! STEP 3:  Set up your chef-repo GitHub Repository for controlling your Chef Org
|-
|

Reference the following example/template for these steps, see https://git.target.com/bullseye/chef-repo-bullseye
* If you don't already have a team GitHub Org, create one called ''team_name'' ''ex. Bullseye''
* Create a new repo in your team Git Org called ''chef-repo-<chef-org-name>''
* Copy (do not fork) the contents in the example link above and upload to your new repo.  This will pre-populate it with the files and folders required by Jenkins as well as for managing/controlling your Chef Org.  See the README.md in the example for descriptions of each file/folder.
* Update the Jenkinsfile approprately - plug in your Chef NUID under CHEF_USER, enter the CHEF_URL (https) for your Chef org, and credentialsid name should match the name you will use in the Jenkins set up below. i.e. cheforgname-chef-key
* Update .chef/knife.rb to use your Chef Org name under orgname
* In order for the pipeline to watch your repository in Github, you need to enable a web hook. To create/enable a web hook: 
** Navigate to your <chef-cookbook-git-repo>, click Settings, go to Hooks & Services, and click Add Webhook.   
** Add the Jenkins server URL - i.e. https://jkn.master1.target.com/github-webhook/.  <-- Use whichever Jenkins Master your top-level folder resides on
** Select content type to be ''application/x-www-form-urlencoded''.  
** After populating the web hook fields, click the Add Webhook button to enable it.  
** You should see a green check mark confirming connectivity.  Below is what the web hook should look like.
[[File:Bullseye_webhooks.png|400px]]
|}

{| class="mw-collapsible mw-collapsed wikitable"
! STEP 4: Setup a new Jenkins job to watch for changes to your Git repo
|-
|
If using Target's enterprise Jenkins, these steps require that you already have a Top-Level folder with appropriate permissions to create a new job.

Within your top-level folder:
*Add a new 'Secret File' credential that contains the private key for the chef user doing the uploads to Chef. On the left menu options, choose Credentials->Global credentials (unrestricted)->Add Credential. Select Kind->Secret File.  Choose File->Select the .pem of your Chef NUID.  Give it a Description.  Be sure to click on Advanced and in the ID field, specify the credentialsid name you previously updated in the Jenkinsfile.  These names MUST match.
*Create a new 'Pipeline' job by selecting New-Item from the left menu - name it <Org_Name>Pipeline  ex. BullseyePipeline
*Select the Pipeline radio button
*Check box for GitHub Project and enter the URL (https) of your project i.e. https://git.target.com/bullseye/chef-repo-bullseye
*Specify the 'Build when change is pushed to GitHub' trigger
*Specify 'Pipeline script from SCM' and specify Git as the SCM
*Specify the Repository URL - i.e. git@git.target.com:bullseye/chef-repo-bullseye.git

For detailed information on the Jenkins Pipeline Plug-in https://jenkins.io/doc/pipeline/

|}

== Post Chef Onboarding Tasks ==
{| class="mw-collapsible mw-collapsed wikitable"
!Deploying Cookbooks to Your Chef Org
|-
|

A '''Berksfile''' will be used to manage/control the cookbooks that get uploaded to your core Chef Organization and eventually applied to the nodes.  This Berksfile is managed by your team in the ''chef-repo-*'' and is moved through the pipeline in the workflow described above for data bags, environments, and roles.  It's required that your Berksfile set its sources as '' source "https:/supermarket.target.com'' and '' source "https:/supermarket.chef.io'' which means a prerequisite to consuming the cookbooks or dependent cookbooks in your Berksfile is that they are already in Supermarket.  We recommend only adding the cookbooks that are explicitly called in your nodes run list, as Berkshelf is able to handle the dependency management and upload those dependencies to your Chef Org.  Remember: Your team is the gatekeeper for what gets deployed to your Org and therefore your nodes.  The GitHub chef-repo-<org-name> repository owner/admin is responsible/accountable for any changes to the Chef Org.



''Here is an example what your Berksfile should look like.  Verify the source is pointing to Target Supermarket first, followed by Chef Community Supermarket and then only add the cookbooks you are calling out in your nodes run list - Berkshelf will handle your dependencies for you.''
 [[File:bullseye-berksfile-core.png|700px]]

To Deploy a cookbook to your Chef Org in core:

# Submit PR against the Berksfile in your team’s Git Repo
# Your team is responsible for reviewing/merging PR
 <nowiki>https://git.target.com/<your_team>/chef-repo-<org-name></nowiki>
|}

{| class="mw-collapsible mw-collapsed wikitable"
! Deploying Chef Environments, Roles, and Data Bags
|-
|

Chef '''environments, roles, and databags''' will be used to manage/control the configuration of your Chef Organization and therefore the nodes.  The data bags, environments, and roles should be stored in .json format in the corresponding pre-populated folders.  Once fully setup with the pipeline, Jenkins will trigger on a merged PR against this Git repo and will upload the repository to your Chef Org.  This ''chef-repo-<org-name>'' is fully managed by your team meaning the maintainers/pull request approvers are fully responsible/accountable for changes to the Chef Org. 

''Here is what your repo should look like:''
 [[File:Bullseye chef-repo-ss.png|700px]]

For more information around how to configure data bags, environments, and roles in code, refer to the links below.
* Data Bags: https://docs.chef.io/data_bags.html
* Environments: https://docs.chef.io/environments.html#json
* Roles: https://docs.chef.io/roles.html#json

To publish and make data bags, environments, and roles available to your Chef Org in the secure segment
* Submit a PR against your team's GitHub repository: '''chef-repo-*'''
** NOTE: Your team is responsible for reviewing and merging PR
 <nowiki>https://git.target.com/<your_team>/chef-repo-<org-name></nowiki>
|}

{| class="mw-collapsible mw-collapsed wikitable"
! Bootstrapping Nodes to Chef Org
|-
|

Please refer to Chef documentation:

* Install Bootstrap: https://docs.chef.io/install_bootstrap.html
* Knife Bootstrap: https://docs.chef.io/knife_bootstrap.html

|}

== Links ==
Follow the links below to access patterns and setup/onboarding for Chef Pipelines in Core, DMZ or Secure Segments at Target.

[[File:chef-dmz.png|250px]] [[File:chef-core.png|260px]] [[File:chef-ss.png|250px]]

* http://wiki.target.com/tgtwiki/index.php/Chef_Pipeline_for_Secure_Segments
* http://wiki.target.com/tgtwiki/index.php/Chef_Pipeline_for_DMZ
* http://wiki.target.com/tgtwiki/index.php/Chef_Pipeline_for_Core
* https://supermarket.target.com

[[Category:Chef]]
[[Category:Automation]]
[[Category:Pipeline]]

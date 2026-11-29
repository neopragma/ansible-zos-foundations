[Back to Labs](../labs.md)

# Lab: AAP 1: Import your Ansible project to the AAP

## Goal 

Import an Ansible project into the AAP and verify the inventory and variables were imported as expected.

## Steps

### Step 1. Sign on to the Ansible Automation Platform

Open a Web browser on your development system and navigate to the Ansible Automation Platform by entering the IP address provided for the class AAP instance. Specify HTTPS rather than HTTP. 

Your browser will flag the site as "unsafe." Use the browser's functionality to override that warning and proceed to the site. After you've done that once, it shouldn't be necessary to do it every time thereafter.

### Step 2. Find the appropriate QuickStart tutorial 

If the AAP doesn't display the navigation window by default, use the hamburger icon in the upper left-hand corner of the window to open it. 

Find the QuickStarts menu item and choose it. Find the QuickStart tutorial about creating a project and follow it. 

The way you want to create the project is to import it from your GitHub repository. 

All students will be using the same AAP instance and importing projects that are basically the same. To keep things straight, prefix your project name on the AAP with your initials. 

Notes: 

- When the QuickStart tutorial mentions Rulebook Activation, it means Project Name.
- Specify the Default organization.
- Specify execution environment ee-ibmz-core-2-14-18. This has been predefined for you.
- Source Control Type is Git.
- Skip "Content signature validation credential".
- Source Control URL is the URL of your GitHub repo. 
- Source Control branch/tag/commit is probably "main" unless you explicitly changed it in your fork of the repo.
- Skip "Source control refspec".
- Source Control Credential is your passkey for accessing GitHub. You can define it later.
- In the Options at the bottom of the form, you might consider "Update revision on launch." This causes the AAP to pull the latest version of your project from GitHub just before launching any template that uses the project. You can set this later.

Certain things have to be defined in a particular order, or the procedure won't work. Go ahead and try what seems to make sense to you and deal with any issues as best you can. This approach is by design, as you need to get used to the way the AAP behaves.

After you've tried to work through any issues on your own for a few minutes, the instructor will help you complete the process if necessary. You can also work collaboratively with other participants in the class; it isn't a contest.

### Step 3. Verify the results 

You should end up with an inventory and a project. The environment variables defined in your standalone Ansible project should appear under the inventory's host or group variables. The AAP picks up this information automatically provided the standalone project has the standard directory structure and contents. Otherwise, you might have to copy these values to the AAP manually.

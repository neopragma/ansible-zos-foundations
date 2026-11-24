[Back to Labs](../labs.md)

# Lab: Workflow 1: One cycle through the workflow

## Goal 

Practice using the workflow you will use for lab exercises throughout the course.

## Steps

### Step 1. Ensure you have the current version of your project.

On your development system, use the appropriate git commands on a command line or the equivalent functions in your IDE/text editor to ensure the copy of the ansible-zos-foundations repo on your local system is the same version as the one on GitHub. 

Either you (a) already know how to do this, (b) you've seen how to do it in a class presentation, or (c) you can find documentation or an explanation of how to do it online. 

### Step 2. Finish coding a partially-complete Ansible playbook 

Using VSCode or the IDE/Editor of your choice, edit the playbook in ```/ansible/playbooks/zos_ping.yml```. The purpose of the playbook is to use the module ```zos_ping``` from collection ```ibm.ibm_zos_core``` to ping the z/OS host used in this class. 

The incomplete playbook contains one task named "Display response". Your challenge is to add a task before "Display response" named "Ping z/OS" that pings the z/OS host and captures the response in an Ansible variable that is referenced in the "Display response" task. 

To complete this step you must locate the Ansible documentation online and look up module ```zos_ping``` to see how to code a playbook task that uses it. If you don't know where to find the documentation you can (a) do an Internet search for it or (b) look for the relevant link in the document ```/links.md``` in this repo. 

Do not use an LLM for this exercise. 

### Step 3. Stage your changes, commit them, and push to GitHub

Using either (a) the command line, (b) a GUI git client, or (c) your IDE/Editor's VCS integration feature, stage the changes, commit them with an appropriate message, and push to GitHub. 

### Step 4. Bring the latest version of your project into your Ansible Control Node

Use ssh to connect to your Ansible Control Node. There, clone the GitHub repo (first time only) or pull the repo (subsequent times) to get the latest version of your forked ```ansible-zos-foundations``` project. 

### Step 5. Run the modified ping playbook 

Run an ```ansible-playbook``` command on the command line to execute your new version of the ```zos_ping.yml``` playbook. The z/OS system should respond with "pong."

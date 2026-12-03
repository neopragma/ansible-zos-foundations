[Back to Labs](../labs.md)

# Lab: z/OS 12: Use retry, until, and delay

## Goal 

Learn how to use the Ansible retry feature in playbooks.

## Steps

### Step 1. Find relevant documentation

Find the Ansible documentation about using retries in playbook tasks.

### Step 2. Enhance a previous playbook

In Labs z/OS 6 and z/OS 7 you developed playbooks that allocate PDSEs to support application development on z/OS. Given the use case of provisioning source libraries for developers, it's useful to seed the libraries with sample members. 

Create a new playbook based on one of those you developed previously that copies files from the Control Node (the AAP instance) into PDSEs that you allocated on the z/OS host.

The seed members don't have to contain "real" code that would work on the z/OS system. The purpose of the exercise is to set up a playbook that does retries and checks for correct results. 

The presentation slides contain a basic example, and the online documentation explains the relevant details.

### Step 3. Sync your project with the Ansible Automation Platform (AAP)

Access the AAP via a Web browser. Sync your project, unless you set the option to sync automatically before launching AAP templates (not the same as Ansible templates).

### Step 4. Create an AAP template to run the playbook. 

Use the AAP Web UI to create an AAP template to run your playbook.

### Step 5. Launch the template in the AAP to run the playbook

Launch the template you just created. 

### Step 6. Repeat the development/test cycle as needed

Repeat the development cycle until you are satisfied with the result.
[Back to Labs](../labs.md)

# Lab: z/OS 12: Use block, rescue, and always

## Goal 

Learn how to handle exceptions gracefully with the block-rescue-always pattern.

## Steps

### Step 1. Find relevant documentation

Find the Ansible documentation about using block, rescue, and always in playbook tasks.

### Step 2. Enhance a previous playbook

In Lab z/OS 12 you developed a playbook that retries attempts to copy files to z/OS hosts. It is still possible that the play will fail when the specified number of retries is not successful. 

Using that playbook at a starting point, create a new playbook that handles the case when the play fails despite the retries. Add block, rescue, and always functionality to handle the failure case gracefully.

### Step 3. Sync your project with the Ansible Automation Platform (AAP)

Access the AAP via a Web browser. Sync your project, unless you set the option to sync automatically before launching AAP templates (not the same as Ansible templates).

### Step 4. Create an AAP template to run the playbook. 

Use the AAP Web UI to create an AAP template to run your playbook.

### Step 5. Launch the template in the AAP to run the playbook

Launch the template you just created. 

### Step 6. Repeat the development/test cycle as needed

Repeat the development cycle until you are satisfied with the result.
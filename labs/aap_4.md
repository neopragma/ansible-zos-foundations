[Back to Labs](../labs.md)

# Lab: AAP 4: Create a template and run playbooks

## Goal 

Learn to create and launch a template for a playbook you have executed from your individual Control Node.

## Steps

### Step 1. Sign on to the Ansible Automation Platform

Open a Web browser on your development system and navigate to the Ansible Automation Platform by entering the IP address provided for the class AAP instance. Specify HTTPS rather than HTTP. 

### Step 2. Navigate to the form to create a template

Navigate to Automation Execution => Infrastructure => Templates. Choose "Create template".

Give the credential a name, remembering to prefix it with your initials.

Choose the appropriate organization, execution environment, credential, project, and playbook. Try playbook zos_ping first, then try one that does more work than that.

### Step 3. Run it

Launch the template and see that it runs the same way on the AAP as it did on your Control Node.
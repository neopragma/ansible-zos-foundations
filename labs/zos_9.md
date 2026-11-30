[Back to Labs](../labs.md)

# Lab: z/OS 9: Use template JCL to create a VSAM KSDS

## Goal 

Define a Jinja2 template for JCL to run several IDCAMS commands in a single job step. Write a playbook that populates Ansible variables referenced in the template.

## Steps

### Step 1. Create JCL template

A sample jobstream is available in the project repo under ```jcl/CREKSDS.jcl```. Use it as a guide to create a Jinja2 template containing JCL to run the IDCAMS utility on z/OS.

### Step 2. Create an Ansible playbook to submit the IDCAMS JCL

Write an Ansible playbook that provides values for the variables you defined in the Jinja2 template. 

### Step 3. Sync your project with the Ansible Automation Platform (AAP)

Access the AAP via a Web browser. Sync your project, unless you set the option to sync automatically before launching AAP templates (not the same as Ansible templates).

### Step 4. Create an AAP template to run the playbook. 

Use the AAP Web UI to create an AAP template to run your playbook.

### Step 5. Launch the template in the AAP to run the playbook

Launch the template you just created. 

### Step 6. Repeat the development/test cycle as needed

Repeat the development cycle until you are satisfied with the result.
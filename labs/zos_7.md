[Back to Labs](../labs.md)

# Lab: z/OS 7: Extract a role to submit a single job

## Goal 

Extract a role that performs a single job submission and restructure the playbook to include that role. Use the example given in the class presentation as a guide.

## Steps

### Step 1. Create subdirectories for roles

You'll need to save your new role under ```playbooks/roles/[role name]/tasks/main.yml```.

Copy or move your Jinja2 JCL template file to ```playbooks/roles/[role name]/templates/[template name].j2```.

### Step 2. Extract the task(s) you want to be handled by the new role

Copy the tasks you would like to be handled by the role from the playbook to ```playbooks/roles/[role name]/tasks/main.yml```. 

Modify the playbook to have one task that includes the new role. 

Define a ```var``` containing a sequence (list) of dictionaries containing the details of each data set you want to allocate, such as data set name, primary and secondary space allocation, and anything else that needs to be supplied to the Jinja2 template. 

Have the new task loop over the sequence and invoke the role to allocate each library.

### Step 3. Sync your project with the Ansible Automation Platform (AAP)

Access the AAP via a Web browser. Sync your project, unless you set the option to sync automatically before launching AAP templates (not the same as Ansible templates).

### Step 4. Create an AAP template to run the playbook. 

Use the AAP Web UI to create an AAP template to run your playbook.

### Step 5. Launch the template in the AAP to run the playbook

Launch the template you just created. 

### Step 6. Repeat the development/test cycle as needed

Repeat the development cycle until you are satisfied with the result.
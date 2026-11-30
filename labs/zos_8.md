[Back to Labs](../labs.md)

# Lab: z/OS 8: Use zos_data_set to allocate libraries

## Goal 

Build a playbook structured like the one you created in lab z/OS 7, but instead of using zos_submit, use zos_data_set to allocate the libraries.

## Steps

### Step 1. Find the documentation for zos_data_set

Look for the Ansible documentation on ibm.ibm_zos_core.zos_data_set. See how to allocate source libraries without using JCL.

### Step 2. Develop and test the playbook

Using your solution for lab z/OS 7 as a guide, develop a playbook that allocates the six source libraries using features supported in the Ansible module zos_data_set.

### Step 3. Sync your project with the Ansible Automation Platform (AAP)

Access the AAP via a Web browser. Sync your project, unless you set the option to sync automatically before launching AAP templates (not the same as Ansible templates).

### Step 4. Create an AAP template to run the playbook. 

Use the AAP Web UI to create an AAP template to run your playbook.

### Step 5. Launch the template in the AAP to run the playbook

Launch the template you just created. 

### Step 6. Repeat the development/test cycle as needed

Repeat the development cycle until you are satisfied with the result.
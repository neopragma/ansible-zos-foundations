[Back to Labs](../labs.md)

# Lab: z/OS 10: Use module zos_raw to create a VSAM KSDS

## Goal 

Learn how to define a VSAM KSDS using features provided in the zos_raw module. 

## Steps

### Step 1. Find relevant documentation

Look for documentation about the zos_raw. You can also use an AI assistant to help with this lab. 

### Step 2. Create an Ansible playbook

Write an Ansible playbook that carries out the same steps as the JCL you prepared in lab z/OS 9, but using features of module ```zos_raw``` from collection ```ibm.ibm_zos_core```.

### Step 3. Sync your project with the Ansible Automation Platform (AAP)

Access the AAP via a Web browser. Sync your project, unless you set the option to sync automatically before launching AAP templates (not the same as Ansible templates).

### Step 4. Create an AAP template to run the playbook. 

Use the AAP Web UI to create an AAP template to run your playbook.

### Step 5. Launch the template in the AAP to run the playbook

Launch the template you just created. 

### Step 6. Repeat the development/test cycle as needed

Repeat the development cycle until you are satisfied with the result.
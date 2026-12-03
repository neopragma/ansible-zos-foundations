[Back to Labs](../labs.md)

# Lab: z/OS 14: Check the version of ibm_zos_core at runtime

## Goal 

Learn how to execute selected tasks based on the current version of ibm_zos_core.

## Steps

### Step 1. Find relevant documentation

Find the Ansible documentation about the ansible builtin module, ```command```.

### Step 2. Develop a new playbook

Develop a playbook that tests the version of collection ```ibm.ibm_zos_core``` at runtime and executes a trivial task when the version is below a given level and a different task when the version is at or above another level.

For example, to use features of module ```zos_user``` to manage RACF user profiles, you must be running at least version 2.0.0 of ```ibm.ibm_zos_core```. If your version is below 2.0.0, you must use module ```tso_command``` to perform the equivalent actions.

The [Version Compatibility Matrix](https://ibm.github.io/z_ansible_collections_doc/ibm_zos_core/docs/source/resources/releases_maintenance.html) might be useful for deciding which version levels you want to look for in your playbook. For purposes of this lab, the exact version level isn't important. 

### Step 3. Sync your project with the Ansible Automation Platform (AAP)

Access the AAP via a Web browser. Sync your project, unless you set the option to sync automatically before launching AAP templates (not the same as Ansible templates).

### Step 4. Create an AAP template to run the playbook. 

Use the AAP Web UI to create an AAP template to run your playbook.

### Step 5. Launch the template in the AAP to run the playbook

Launch the template you just created. 

### Step 6. Repeat the development/test cycle as needed

Repeat the development cycle until you are satisfied with the result.
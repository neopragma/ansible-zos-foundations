[Back to Labs](../labs.md)

# Lab: z/OS 1: List data sets

## Goal 

List the data sets defined under your own high-level qualifier on the class z/OS instance using (1) TSO, (2) ISPF, (3) Ansible.

## Steps

### Step 1. Sign on to TSO via your 3270 terminal emulator

Using the credentials provided to you, sign on to TSO on the class' z/OS instance. 

### Step 2. Enter the TSO command to list data sets 

Navigate to ISPF Option 6 (or exit ISPF and stay in TSO, at the READY prompt, as you prefer). 

Enter the LISTDS command with a parameter that will filter the results to show all data sets under your own high-level qualifier. 

### Step 3. Use the ISPF Data Set List Utility to list data sets

Navigate to ISPF Option 3.4. Fill in the fields necessary to achieve the same result as you did in Step 2. 

### Step 4. Develop an Ansible playbook to list your z/OS data sets 

Copy playbook ```zos_ping.yml``` to a new file named ```zos_listds.yml```. Keep the top portion of the file, as that part is common to playbooks that access the z/OS host. Remove the zos_ping tasks and replace them with tasks to submit a TSO LISTDS command. 

Use module ```zos_tso_command``` from collection ```ibm.ibm_zos_core```. Look up documentation and/or examples to help you complete the code. 

### Step 5. Stage your changes, commit them, and push to GitHub

Using either (a) the command line, (b) a GUI git client, or (c) your IDE/Editor's VCS integration feature, stage the changes, commit them with an appropriate message, and push to GitHub. 

### Step 6. Bring the latest version of your project into your Ansible Control Node

Use ssh to connect to your Ansible Control Node. There, clone the GitHub repo (first time only) or pull the repo (subsequent times) to get the latest version of your forked ```ansible-zos-foundations``` project. 

### Step 7. Run the LISTDS playbook 

Run an ```ansible-playbook``` command on the command line to execute your new  ```zos_listds.yml``` playbook. 

### Step 8. Parse the output and display the list of data set names 

Extract the relevant elements from the JSON document returned from the z/OS host and display the list of data set names. 

The first time, you may want to dump out the JSON document so you can see what it contains and how the elements are named.

### Step 9. Repeat steps 5, 6, 7, and 8 as needed to complete the lab.

Repeat the development cycle until you are satisfied with the result.

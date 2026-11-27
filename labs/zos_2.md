[Back to Labs](../labs.md)

# Lab: z/OS 2: Allocate sequential data set with TSO

## Goal 

Allocate a sequential data set using a TSO command on z/OS, then issue the same command from an Ansible playbook.

## Steps

### Step 1. Sign on to TSO via your 3270 terminal emulator

Using the credentials provided to you, sign on to TSO on the class' z/OS instance. 

### Step 2. Enter the TSO command to allocate a sequential data set 

Navigate to ISPF Option 6 (or exit ISPF and stay in TSO, at the READY prompt, as you prefer). 

Enter the ALLOC command with appropriate parameters to allocate a sequential data set with the following attributes:

- Data Set Name: [userid].TEST.QSAM1
- Data Set Organization: Physical Sequential 
- Logical Record Length: 80
- Block Size: 32000
- Space Allocation Unit: Tracks
- Primary Allocation: 5
- Secondary Allocation: 2

### Step 3. Use LISTDS to verify the data set's attributes

Navigate to ISPF Option 6. Enter the LISTDS command for the data set you just created and verify that it has the attributes you intended. 

### Step 4. Develop an Ansible playbook to create a sequential data set 

Create a new playbook named ```alloc_qsam_with_tso_command.yml```. 

Use module ```zos_tso_command``` from collection ```ibm.ibm_zos_core``` to submit the same TSO ALLOC command you used in Step 2. 

The playbook must be idempotent. This means that if a data set of the same name already exists, it must be deleted and a "fresh" one allocated. 

Use TSO commands to delete and allocate the data set. Don't use the ```zos_data_set``` module for this lab (that comes later). 

You might find module ```zos_stat``` useful, as well. 

### Step 5. Stage your changes, commit them, and push to GitHub

Using either (a) the command line, (b) a GUI git client, or (c) your IDE/Editor's VCS integration feature, stage the changes, commit them with an appropriate message, and push to GitHub. 

### Step 6. Bring the latest version of your project into your Ansible Control Node

Use ssh to connect to your Ansible Control Node. There, pull the repo to get the latest version of your forked ```ansible-zos-foundations``` project. 

### Step 7. Run the playbook to allocate the sequential data set 

Run an ```ansible-playbook``` command on the command line to execute your new  ```alloc_qsam_with_tso_command.yml``` playbook. 

### Step 8. Parse the output and display the list of data set names 

Display the JSON output returned from the TSO command.

### Step 9. Repeat steps 5, 6, 7, and 8 as needed to complete the lab.

Repeat the development cycle until you are satisfied with the result.

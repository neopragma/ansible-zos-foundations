[Back to Labs](../labs.md)

# Lab: z/OS 3: Allocate a source library using ISPF and zos_data_set

## Goal 

Allocate a sequential data set through ISPF panels, then do the same in a playbook using module ```zos_data_set```.

## Steps

### Step 1. Sign on to TSO via your 3270 terminal emulator

Using the credentials provided to you, sign on to TSO on the class' z/OS instance. 

### Step 2. Use the ISPF Data Set Utility panels to allocate a library for source code 

Navigate to ISPF Option 3.2. Fill in the fields on the panels to allocate a data set with the following attributes:

- Data Set Name: [userid].LAB.SRCLIB
- Data Set Organization: Partitioned Organization 
- DSN Type: LIBRARY 
- Logical Record Length: 80
- Block Size: 32000
- Space Allocation Unit: Tracks
- Primary Allocation: 5
- Secondary Allocation: 2

### Step 3. Use ISPF Option 3.4 to verify the data set's attributes

Navigate to ISPF Option 3.4. List information for the data set you allocated in Step 2 to ensure it has the attributes you intended. 

### Step 4. Develop an Ansible playbook to create a source library 

Create a new playbook named ```alloc_source_library_with_zos_data_set.yml```. 

Use module ```zos_data_set``` from collection ```ibm.ibm_zos_core``` to allocate the same data set you did in Step 2. 

Find the documentation for ```zos_data_set``` and use your understanding of PDSE data set attributes to choose the appropriate parameters for your new library. 

The playbook must be idempotent. This means that if a data set of the same name already exists, it must be deleted and a "fresh" one allocated. 

### Step 5. Stage your changes, commit them, and push to GitHub

Using either (a) the command line, (b) a GUI git client, or (c) your IDE/Editor's VCS integration feature, stage the changes, commit them with an appropriate message, and push to GitHub. 

### Step 6. Bring the latest version of your project into your Ansible Control Node

Use ssh to connect to your Ansible Control Node. There, pull the repo to get the latest version of your forked ```ansible-zos-foundations``` project. 

### Step 7. Run the playbook to allocate the sequential data set 

Run an ```ansible-playbook``` command on the command line to execute your new  ```alloc_source_library_with_zos_data_set.yml``` playbook. 

### Step 8. Parse the output and display the list of data set names 

Display the JSON output returned from the z/OS host.

### Step 9. Repeat steps 5, 6, 7, and 8 as needed to complete the lab.

Repeat the development cycle until you are satisfied with the result.

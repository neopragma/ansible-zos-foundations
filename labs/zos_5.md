[Back to Labs](../labs.md)

# Lab: z/OS 5: Allocate a source library using JCL and zos_submit

## Goal 

Practice submitting JCL on the z/OS host and JCL on the Control Node.

## Steps

### Step 1. Create a JCL member in your JCL library

If you haven't created a JCL library for yourself on the z/OS system, sign on to TSO/ISPF and use the ISPF panels to create one named <youruserid>.LAB.JCL. It needs DSORG PO, RECFM FB, LRECL 80, BLKSIZE any even multiple of 80, and DSNTYPE LIBRARY.

Working in your development environment (e.g., VSCode), create a file named CRSRCLIB and code JCL to execute the z/OS utility IEFBR14, first to delete the library unconditionally, and then to create it fresh. 

Use the file transfer function of your 3270 terminal emulator to copy the local file CRCSRLIB to <youruserid>.LAB.JCL(CRSRCLIB) on the z/OS instance.

### Step 2. Submit the job from TSO on z/OS and check the result

Sign on to TSO/ISPF on the z/OS instance and submit the JCL you created in Step 1. Review the output on SDSF. Correct any errors and re-try the job until it's working as expected. 

### Step 3. Submit the job from Ansible and check the result

Create a new playbook named ```create_source_library_via_jcl.yml```. It can be based on your playbook, ```submit_job_via_zos_submit.yml```.

### Step 4. Stage your changes, commit them, and push to GitHub

Using either (a) the command line, (b) a GUI git client, or (c) your IDE/Editor's VCS integration feature, stage the changes, commit them with an appropriate message, and push to GitHub. 

### Step 5. Bring the latest version of your project into your Ansible Control Node

Use ssh to connect to your Ansible Control Node. There, pull the repo to get the latest version of your forked ```ansible-zos-foundations``` project. 

### Step 6. Run the playbook to allocate the sequential data set 

Run an ```ansible-playbook``` command on the command line to execute your new  ```create_source_library_via_jcl.yml``` playbook. 

### Step 7. Parse the output and display the list of data set names 

Display the JSON output returned from the z/OS host.

### Step 8. Repeat steps 4, 5, 6, and 7 as needed to complete the lab.

Repeat the development cycle until you are satisfied with the result.

### Step 9. Submit the same job with JCL residing on the Control Node

Create a subdirectory under your ```playbooks``` directory named ```jcl```.

Copy the corrected, working version of the JCL to a file named ```jcl/CRSRCLIB.jcl```.

Make a copy of your ```create_source_library_via_jcl.yml``` playbook and call it ```create_source_library_via_local_jcl.yml```. 

Consult the Ansible documentation to learn how to write a playbook task that submits JCL that resides on the Control Node rather than on the z/OS host. 

Modify ```create_source_library_via_local_jcl.yml``` so that the playbook submits JCL that resides on the Control Node in file ```jcl/CRSRCLIB.jcl``` instead of the JCL that resides on the z/OS host.

### Step 10. Get this version of the playbook working

Repeat steps 4, 5, 6, and 7 for playbook ```create_source_library_via_local_jcl.yml``` until you are satisfied with the result. 
[Back to Labs](../labs.md)

# Lab: z/OS 4: Submit a job using module zos_submit
## Goal 

Practice using the ```zos_submit``` module from collection ```ibm.ibm_zos_core``` to submit a job and check the result.

## Steps

### Step 1. Develop an Ansible playbook to submit a z/OS job

Create a new playbook named ```submit_job_via_tso_submit.yml```. It can be based on the sample playbook, ```submit_job_via_tso.yml```.

Find the documentation for ```zos_submit``` and write an Ansible task that submits the same JCL as the sample playbook, ```submit_job_via_tso_submit.yml```. The library and member referenced in that playbook already exist on the lab z/OS instance. 

Use ```ansible.builtin.debug``` to display the entire JSON document returned from the host. In a separate step, use ```ansible.builtin.assert``` to check the RC value in the JSON document, as is done in the sample playbook.

### Step 5. Stage your changes, commit them, and push to GitHub

Using either (a) the command line, (b) a GUI git client, or (c) your IDE/Editor's VCS integration feature, stage the changes, commit them with an appropriate message, and push to GitHub. 

### Step 6. Bring the latest version of your project into your Ansible Control Node

Use ssh to connect to your Ansible Control Node. There, pull the repo to get the latest version of your forked ```ansible-zos-foundations``` project. 

### Step 7. Run the playbook to allocate the sequential data set 

Run an ```ansible-playbook``` command on the command line to execute your new  ```submit_job_via_zos_submit.yml``` playbook. 

### Step 8. Parse the output and display the list of data set names 

Display the JSON output returned from the z/OS host.

### Step 9. Repeat steps 5, 6, 7, and 8 as needed to complete the lab.

Repeat the development cycle until you are satisfied with the result.

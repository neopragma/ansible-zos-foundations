[Back to Labs](../labs.md)

# Lab: z/OS 6: Allocate multiple source libraries using JCL and zos_submit

## Goal 

Use an Ansible template to define boilerplate JCL and write a playbook to allocate multiple z/OS source libraries using a loop.

## Steps

### Step 1. Copy your CRSRCLIB JCL to your Ansible project

In Lab 5 you created a playbook named ```create_source_library_via_local_jcl.yml``` that creates one source library using JCL stored in file ```jcl/CRSRCLIB.jcl``` on the Control Node. 

Create a subdirectory named ```templates``` under ```playbooks``` in your Ansible project and copy ```jcl/CRSRCLIB.jcl``` to a new file, ```playbooks/templates/create_source_library.jcl.j2```. The filename suffix ```.j2``` tells Ansible it is a Jinja2 template file. 

### Step 2. Put placeholders in the JCL template for values that may differ between runs

Consider this hypothetical use case: You company has hired several new application developers who will be supporting z/OS applications. Each developer needs a set of source libraries (PDSEs) for their work. The kinds of source files they will work with include:

- COBOL source
- COBOL copybooks (like include files in other languages)
- BMS mapsets for CICS
- JCL
- SQL scripts to use with SPUFI 
- REXX scripts

Each developer needs all six of these libraries. 

Some developers will work mostly on application programming. Others will work mostly on software testing. 

The high-level qualifier of the data set names must be the same as the developer's TSO userid. 

The mid-level qualifier must be DEV for programmers and TST for testers. 

The file names or low-level qualifiers must be COBOL, COPY, BMSMAPS, JCL, SQL, and REXX respectively.

In general they will need more DASD space for COBOL sources and JCL than they will need for BMS mapsets, SPUFI scripts, and REXX scripts.

Edit your template file replacing each occurrence of a value that might differ for different runs with an Ansible variable reference. You can make up variable names that make sense to you. 

For example, for the high-level qualifiers of the data sets you might choose the variable name ```hlq``` and replace hard-coded high-level qualifiers in the template with ```{{ hlq }}```.

### Step 3. Create an Ansible playbook to create the libraries 

You created a playbook in a previous lab that idempotently creates a source library, named ```create_source_library_via_local_jcl.yml```.

For this lab, you want to build a playbook that does the same thing, only using the Jinja2 template as the boilerplate JCL and looping over the Ansible tasks six times for each new hire. Please create data sets for a minimum of two developers, one who is a programmer and one who is a tester. 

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
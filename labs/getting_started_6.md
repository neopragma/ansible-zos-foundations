[Back to Labs](../labs.md)

# Lab: Getting Started 6: Access your Ansible Control Node via ssh

## Goal 

Ensure you are able to access your Ansible Control Node.

## Steps

### Step 1. Open a terminal or command window on your system.

If you are using a Linux or UNIX system (including MacOS), open a terminal window. If you are using Microsoft Windows, open a command window. If you are using the Windows Subsystem for Linux (WSL), follow lab instructions for Linux users.

### Step 2. Ensure you have the dynamic_key.pem file

Verify that you have the ```dynamic_key.pem``` file provided for this class on your local system and you know the path to the file from the project's root directory.

### Step 3. Change to the project's root directory 

Use the ```cd``` command to change to the root directory of project ```ansible-zos-foundations```. The location on your local system depends on where you issued the ```git clone``` command to copy the repo. 

### Step 4. Enter an ssh command to sign on to your Control Node

Enter a command of the form ```ssh -i [path to dynamic_key.pem] ansible@[ip_address]``` where [path to dynamic_key.pem] points to the dynamic_key.pem file and [ip_address] is the IP address of the Ansible Control Node instance assigned to you.

If you are unable to connect to the Control Node or your userid does not appear to be authorized, ask the instructor for assistance to troubleshoot.
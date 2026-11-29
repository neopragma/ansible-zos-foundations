[Back to Labs](../labs.md)

# Lab: AAP 3: Create an inventory source and sync it

## Goal 

To load your dynamic inventory into the AAP, you need to define an inventory source. 

## Steps

### Step 1. Sign on to the Ansible Automation Platform

Open a Web browser on your development system and navigate to the Ansible Automation Platform by entering the IP address provided for the class AAP instance. Specify HTTPS rather than HTTP. 

### Step 2. Define an inventory source

Navigate to Automation Execution => Infrastructure => Inventories and open the Inventory you created in the previous lab. 

Switch to the Sources tab in the Inventory display. 

Choose Create Source. This opens an HTML form.

Give the source a name, remembering to prefix it with your initials.

For source, choose "Sourced from a project." 

Choose the Default organization.

Choose execution environment ee-ibmz-core-2-14-18.

For Inventory file, enter the path to the inventory in your project. If you kept the same directory structure as the original project that you forked, the path is ```ansible/inventory/```.

You do not need to enter or select any credentials for the option, "Sourced from a project." The UI is not very clear about this.

After creating the inventory source, sync it. 

These actions result in the AAP running a job. You can view the results of the job under Automation Execution => Jobs.

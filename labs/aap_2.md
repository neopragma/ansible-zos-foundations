[Back to Labs](../labs.md)

# Lab: AAP 2: Create a dynamic inventory from your Ansible project

## Goal 

Create a dynamic inventory based on the inventory defined in your standalone Ansible project. 

## Steps

### Step 1. Sign on to the Ansible Automation Platform

Open a Web browser on your development system and navigate to the Ansible Automation Platform by entering the IP address provided for the class AAP instance. Specify HTTPS rather than HTTP. 

### Step 2. Find the appropriate QuickStart tutorial 

If the AAP doesn't display the navigation window by default, use the hamburger icon in the upper left-hand corner of the window to open it. 

Find the QuickStarts menu item and choose it. Find the QuickStart tutorial about creating a a dynamic inventory and follow it. 

### Step 2a. Define GitHub credential

Prefix the name of any AAP artifacts you create with your initial, so everyone will be able to identify their own AAP entries. 

Choose the Default organization. 

For Credential Type, choose GitHub Personal Access Token. 

Copy/paste your token into the field named Token. 

### Step 2b. Create the inventory

Continuing with the QuickStart tutorial, when you select the Create Inventory button it will display a drop-down list of three options:

- Create inventory
- Create smart inventory
- Create constructed inventory

The option you want is "Create inventory".

### Step 3. Verify the results 

You should end up with an inventory that shows up in the list under Automation Infrastructure => Infrastructure => Inventories. It will not yet be usable. 
